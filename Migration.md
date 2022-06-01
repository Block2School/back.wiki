> [Return to home](Home)

_**Migrations are used to create tables, update tables, create entries on tables, for anything you have to do inside the database**_

## How to make a migration  

- At the repository root, run: `bash scripts/create_db_update.sh`  
- Enter the name of your migration, it could be like: `create_tablename_xxx` or `update_tablename_xxx`  
- The file is created, you can now edit your SQL command inside  

Your file would be looks like:  
```python
from database import get_database
import postgresql

db = get_database()
# prepare = db.prepare('Your SQL line')
# prepare()
```

_You can also check another migration file to understand how it works._

**Don't forget to push `version` file and your migration file !**