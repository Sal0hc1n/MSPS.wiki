# MySimplePySQL

## Connessione al database
per connettersi ad un db è sufficiente instanziare un nuovo oggetto `msps` e passargi come parametri:
1. `indirizzo del server`
2. `username`
3. `password`
4. `nome del Database`

```python
from MSPS import msps

myDB = msps('address', 'username', 'password', 'db_name')
```

## Esecuzione query
esistono 4 metodi per eseguire una query:

### execute
Con il metodo `execute` verrà eseguita una query passata come paramentro (**NB tutte le query non sono altro che stringhe**) ma non verrà notificat ne se la query è andata a buon fine, ne se ci sono stati degli errori e neppure eventuali output.

```python
myDB.execute("DROP TABLE IF EXISTS Dipendente;")
```

### execute_check
Il metodo `execute_check` ritornerà `True`, se l'esecuzione della query è andata a buon fine, oppure `False` nel caso contrario.
Questo metodo permette anche di impostare messaggi personalizzati in caso di successo oppure di insuccesso.
Ogni volta che una query verrà eseguita, ci sarà il `commit` al database; in caso di insuccesso ci sarà il `rollback`.

```python
# Creazione di una relazione
sql = """CREATE TABLE Dipendente (
         ID CHAR(2) PRIMARY KEY,
         FIRST_NAME VARCHAR(20) NOT NULL,
         LAST_NAME  VARCHAR(20),
         AGE INT,
         SEX CHAR(1),
         INCOME FLOAT);"""

ok  = '|OUT| Relazione Dipendente correttamente creata'
err = '|ERR| Warning: Rollback'

myDB.execute_check(sql, ok, err)
```

output
```
|OUT| Relazione Dipendente correttamente creata
```

### execute_check_fetch
Il metodo `execute_check_fetch` permetterà di svolgere tutte le operazioni possibili con `execute_check`,e in più, quando l'esecuzione della query andrà a buon fine, ritornerà un lista di dizionari dove ogni dizionario sarà composto dal tracciato della tabella di appartenenza,come chiavi, più il record, come valori.

Nel caso in cui la query eseguita non vada a buon fine, oltre al rollback già citato nel metodo `execute_check`, quest metodo ritornerà `None`.

per capire meglio il funzionamento di `execute_check_fetch` verrà "eseguito" un esempio:
data una semplice tabella **dipendente** nella quale ad ogni nome è associato un ID, viene eseguita una query di select-all usando il metodo `execute_check_fetch`.

**Dipendente**

| Nome          | ID            |
| ------------- | ------------- |
| Mario         | M1            |
| Luigi         | L1            |

query
```Python
sql = """SELECT * FROM Dipendente;"""

err = '|ERR| Warning: Rollback 4'

print myDB.execute_check_fetch(sql, None, err)
```

output
```python
committed
[{'Nome':'Mario', 'ID':'M1'}, {'Nome':'Luigi', 'ID':'L1'}]
```

il messaggio `committed` è il messaggio `ok` di default, nel caso in cui non ne venga passato nessuno (si noti infatti il `None` in seconda posizione).

### execute_check_fetch_table
Il metodo `execute_check_fetch_table` permetterà di svolgere tutte le operazioni possibili con `execute_check_fetch`,e in più ritornerà una string con il risultato della query formattato in una rudimentale tabella.

esempio:
avendo una semplice tabella Persona, viene eseguita una query select-all con il metodo `execute_check_fetch_table`.

**Persona**

| Nome | Cognome | Anni | Genere |
| ---- | ------- | ---- | ------ |
| Bill | Clinton | 57   | M      |
| John | Doe     | 37   | M      |
| Lisa | Simpson | 17   | F      |

query
```python
sql = """SELECT * FROM Persona;"""

err = '|ERR| Warning: Rollback 4'

print myDB.execute_check_fetch_table(sql, None, err)
```

output
```
Nome Cognome Anni Genere
---- ------- ---- ------
Bill Clinton 57   M      
John Doe     37   M      
Lisa Simpson 17   F      
```

# Chiusura connessione
per chudere una connessione si invoca il metodo `close`.

```python
# Disconnessione dal server
myDB.close()
```
# mspsTools
i metodi di `fetching` e `table-formatting`sono contenuti in una classe chiamata `mspsTools` e quindi a disposizione per l'utilizzo. Per ulteriori informazioni invito a leggere il [codice](https://github.com/Sal0hc1n/MSPS) o a chiedere chiarimenti.
