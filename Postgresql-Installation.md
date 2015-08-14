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

3. Create a database "lokisscepter", enter it.   
   `CREATE DATABASE lokisscepter;`    
   `\q`    
   `psql -d lokisscepter`    

4. Create a table "infinitestone", set data fields. The paramater "SERIAL" can generate element ID
   automatically and incrementally.    
   `CREATE TABLE infinitestone(stone_id SERIAL, color VARCHAR(20), power VARCHAR(20), holder VARCHAR(20));`
   If success, the response shall be `CREATE TABLE`.

5. Fill data in.    
   `INSERT INTO infinitestone(color, power, holder) VALUES ('Yellow','Mind','Vision');`    
   If success, the response shall be `INSERT 0 1`.

6. Change the owner of database "lokisscepter" to "loki".    
   `ALTER DATABASE lokisscepter OWNER TO loki;`    
   If success, the response shall be `ALTER DATABASE`.

7. Validate.    
   Check content of table "infinitestone".    
   `SELECT * FROM infinitestone;`    
   Use `\du` to check all users, `\list` to check all databases(press q to get out),     
   and `\dt` to check tables in the current database.

# Enable Remote Access
1. If you are in psql, get out.    
   `\q`
2. Locate file
   `psql -t -P format=unaligned -c 'show hba_file';`    
   /etc/postgresql/9.3/main/pg_hba.conf