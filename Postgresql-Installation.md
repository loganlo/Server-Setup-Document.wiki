# Environment
Digital Ocean VM, Postgresql 9.3


# Postgresql Installation    
   `apt-get update`    
   `sudo apt-get install postgresql postgresql-contrib`

# Basic Database Implementation
1. Enter default user    
   `sudo su – postgres`

2. Create a new user "loki" with password "loki"    
   `psql`   
   `CREATE USER loki WITH PASSWORD 'loki';`

3. Create a database "marveltreasure", enter it.   
   `CREATE DATABASE marveltreasure;`    
   `\q`    
   `psql -d marveltreasure`    

4. Create a table "infinitestone", set data fields. The paramater "SERIAL" can generate element ID
   automatically and incrementally.    
   `CREATE TABLE infinitestone(stone_id SERIAL, color VARCHAR(20), power VARCHAR(20), holder VARCHAR(20));`    
   If success, the response shall be `CREATE TABLE`.

5. Fill data in.    
   `INSERT INTO infinitestone(color, power, holder) VALUES ('Yellow','Mind','loki');`    
   If success, the response shall be `INSERT 0 1`.

6. Change the owner of database "marveltreasure" to "loki".    
   `ALTER DATABASE marveltreasure OWNER TO loki;`    
   If success, the response shall be `ALTER DATABASE`.

7. Validate.    
   Check content of table "infinitestone".    
   `SELECT * FROM infinitestone;`    
   Use `\du` to check all users, `\list` to check all databases(press q to get out),     
   and `\dt` to check tables in the current database.

8. Data update.    
   You can add or delete column in a table by following commands:   
   `ALTER TABLE infinitestone ADD firstmovie VARCHAR(20);`    
   `ALTER TABLE infinitestone DROP firstmovie;`    
   Since after Avengers II:Age of Ultron the stone holder have become Vision, we might update our table:    
   `UPDATE infinitestone set holder = 'Vision' WHERE color = 'Yellow';`

# Enable Remote Access
1. If you are in psql, get out.    
   `\q`
2. Locate file pg_hba.conf
   `psql -t -P format=unaligned -c 'show hba_file';`    
   In our case, the result is     
   /etc/postgresql/9.3/main/pg_hba.conf

3. Access pg_hba.conf    
   `nano /etc/postgresql/9.3/main/pg_hba.conf`
4. 
# IPv4 local connections:
host    all         all         0.0.0.0/0         md5

5. Access postgresql.conf    
  `nano /etc/postgresql/9.3/main/postgresql.conf`    
   Modify listen_address     
   `listen_addresses = '*'`    
   After the changes you have to reload the configuration (as a superuser):    
   `SELECT pg_reload_conf();`

6. Start postgresql server    
   `/etc/init.d/postgresql start`
