## Shell Commands for MySQL
Login: `mysql -uroot --password`  
You’ll be prompted for a password; it’s `jd2018`  

Show Databases: `SHOW DATABASES;`  
Select Our Database: `USE junior_design;`  
Show Tables: `SHOW TABLES;`  
Show Table Schema: `DESCRIBE table_name;`  
Show All Data From Table: `SELECT * FROM table_name;`  

You can then run generic statements (select, insert, delete etc) straight from this shell  
To get help: `\h`  

## Pre-populated data  
Each person in our group has our own user: these are login details for your First Last (e.g. Paul Hamill)  
Name: `First Last`  
Email: `first@first.com`  
Salt: `first`  
Password (hashed): `SHA256(first+first) // this works as SHA256(password+salt)`  

