> [Return to home](Home)  

# How to setup the project ?  

> In this page, you can find all setup tutorials for each requirements you'll have to install before starting the project

## Python 3.9.5  

Here is a [linux tutorial](https://linuxhint.com/install-python-3-9-linux-mint/)  

## PIP  
_In coming_

## PostgreSQL  
You need to have PostgreSQL **9.5** due to a PIP library package.

- `sudo apt-get install postgresql-9.5`  

You will also need PgAdmin 4 for managing the database:  

- `sudo apt-get install pgadmin4`

Once you've installed postgreSQL **9.5**, try to execute `sudo -u postgres psql` command. If it's not working follow this instructions:  
- Check inside your file `pg_hba.conf` inside your postgresql repository, what port is used to. Change it to `5432`
- Make sure you're accepting all requests from all IPs (inside the same file too)
- Make sure you're encoding your password with `md5` encryption
- If you've edited a file, you need to execute this command: `sudo service postgresql restart`

You can create a user inside of postgresql prompt:  
`CREATE USER username WITH SUPERUSER PASSWORD 'passwordstring';`

After that, you need to create a server inside pgAdmin4:  
- Name: As you want
- Host: localhost
- Port: 5432
- User: The user you've just created
- Password: User's password

_**Don't forget to add your username and password inside the `.env` file**_

Inside of this server, create a database:  
- Name: Block2School (you'll need to change inside the `.env` the key `PG_DATABASE`

After created it, right click on the database and click on `restore`. Then select the `.sql` file you can [download here](Databases).  
Inside the restore options panel, **enable all DO NOT SAVE options**, then click on restore.  

Congratulations, your database is ready to use ! :tada:

You can now launch the script `start.sh`, it will install all PIP requirements, update your database by adding the new tables, columns, etc... before starting the server project.