> [Return to home](Home)  

**You can find the database [here](https://cdn.discordapp.com/attachments/966279817630711818/980825860493942824/block2school.sql)**  

## Operation  

Here are the 2 basics rules for tables python files:

- Each table of the database needs the `db` variable found in the file `Database.py`
- Each table python file must be created inside `src/database` repository

**Each table file must be inside a class and have the following lines:**  
```python3
import postgresql
from database.Database import db

class NameDatabase():
   def __init__(self, db) -> None:
      self.db = db

nameDb = NameDatabase(db)
```

> _Replace `name` by the name of the table_  

Inside of the class, you can create methods for fetch, insert, delete, update, ... your table. It has to be like:  

```python3
def my_function(self, arg1: any) -> any:
   prepare = self.db.prepare('SELECT col1, col2 FROM my_table WHERE col3 = $1')
   result = prepare(arg1)
   return result
```

It's a mandatory to use `self.db.prepare` method to avoid SQL injection. Replace all `any` type by the type of your parameter and your returning method type.  
You are not allowed to use `*` for fetching all columns, you need to precise only the columns you want fetch.

To import your table class, you have to import the variable you've set outside the class:

```python3
from database.Name import nameDb
```

## Creating a table inside of PostgreSQL  

See the following instructions [here](Migration#how-to-make-a-migration)

## List of existing tables:  
- [Account](Account-Table)
- [AccountDetails](AccountDetails-Table)
- [AccountModeration](AccountModeration-Table)
- [AccountPunishment](AccountPunishment-Table)
- [AccountToken](AccountToken-Table)
- [Tutorials](Tutorials-Table)
- [Category](Category-Table)
- [AccountTutorialCompletion](AccountTutorialCompletion-Table)