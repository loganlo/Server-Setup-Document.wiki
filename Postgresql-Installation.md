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

3. Create a database "lokis scepter", enter it.   
   ``

4. Create a table "infinite stone yellow", fill in data.

5. Change the owner of database "lokis scepter" to "loki".

6. Validate.


# Enable Remote Access
1. If you are in psql, get out.    
   `\q`
2. Locate file
   `psql -t -P format=unaligned -c 'show hba_file';`    
   /etc/postgresql/9.3/main/pg_hba.conf