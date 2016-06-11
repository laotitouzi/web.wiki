mysqld --initialize
mysqld -install
net start mysql 
错误日志会在data目录下的err文件


ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO) 

强制杀mysqld进程

mysqld --skip-grant-tables
     

update mysql.user set authentication_string=password('123qwe') , host = '%' where user='root' and Host = 'localhost'; 

mysqld --initialize           
mysqld -install           
net start mysql            
错误日志会在data目录下的err文件           
           
           
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)                
           
强制杀mysqld进程             
           
--linux           
mysqld_safe --skip-grant-tables;            
           
--windows           
mysqld --skip-grant-tables;           
                
mysql 5.7           
update mysql.user set authentication_string=password('123qwe') , host = '%' where user='root' and Host = 'localhost';            
           
mysql 5.6           
update mysql.user set password=password('123qwe') , host = '%' where user='root' and Host = 'localhost';            
           
修改成功后强制重启mysqld           
           
首次登陆修改密码           
alter set password = password('1234566');


 show variables like '%show_compatibility_56%';     
set global show_compatibility_56=on;          


mysql -u root -p      
> CREATE USER 'tutorialuser'@'localhost' IDENTIFIED BY 'tutorialmy5ql';        
> GRANT ALL PRIVILEGES ON *.* TO 'tutorialuser'@'localhost';         
> FLUSH PRIVILEGES;          