Welcome to the SMSExplorer wiki!

### Access database
On the database container, access the terminal and type the following.
```
-- Spawn bash in a container
-- Get container name and connect to database container (<name> should be smsexplorer-database-1)
docker container ls 
sudo docker exec -it <name> bash

-- Connect to database server
psql -u postgres 

-- List all databases
# \l

-- Connect to a database (<db_name> should be postres)
# \c <db_name>

-- List all tables in the database
# \dt

-- Dump the entire data table
# SELECT * FROM DATA;
```