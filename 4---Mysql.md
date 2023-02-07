## Cheat sheet mysql command

[cheat_sheet_mysql.pdf](https://github.com/deanminik/php-web-app/files/10677794/cheat_sheet_mysql.pdf)

## Cheat sheet data type mysql

[cheat_sheet_data_type_mysql.pdf](https://github.com/deanminik/php-web-app/files/10677847/cheat_sheet_data_type_mysql.pdf)

[For more details ](https://www.databasestar.com/mysql/)

## Run MySQL in the browser

To use the client of Database we are going to use the tool called phpmyadmin

http://localhost/phpmyadmin/

## Create a new database

Click in new 

Add a name and click in create 

## Create a table

Add a name to our table and the number of columns 

Finally, add the all attributes for every column


<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1-mkM0v_czNEaQpwIzMIPZh-2AxbWI97f">

## Insert

Insert data to a table

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1x4vAYFNGuMby5z-FHp7RQWjofSnPYL08">

## Copy query

After go you'll get the query, copy this into your php files 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=155Ci57leOgRkaUm3AlfXJCCFc-xOmSM2">

## Create relationships with courses and students

Create a table like course_student
add 3 properties
id
id_course
id_student

like this 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1ZQoYOAO6IEqwa2UIlmvsKPfsm0wDejE2">

### Add keys

We select the index and add a key to every id 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1SI9BcR0iQPXzQTGoXbY6K8x0BtbD6oIx">

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1iwyZzUCQ-aP_vmqg7OZa616dXQS-eEcN">

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1kQJd-LXaK5ILN2NvUGuYLY-61VJO2Jns">

### Relation

Go to the design option. So close the phpmyadmin and open it again, go to your database and click on this tab 


<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1Pjn8ryg-b9pezwSG-BBfHcDRMN8O07p6">

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1x0j-xCUjvC_LwUcloRK0WLqVOrMTFGvK">

**Then click the relation and add to the key of the table you want to refer so first the table id like student and then select the id of the course_student table in id_student property
**

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1SGCM2mQ-kN8SKC9prdqMHk_OCnjogt0z">

### Cascade

Cascade is used when a row is deleted in students or course, this automatically will be deleted it in course_student table relationship 
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1cJoKQFwkGMKIIQZFKb7fOTixyHx4jaFk">

### NOw we have the relation 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1H2MKc5j696A6Qjjmn1HnLtrE7HNBIIfG">
 
## Add a row in our table created using two ids of the tables 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1Xs6W0M8s1n18gLyKtS3tRWkOFR59aOZT">

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=13fLy_IrdK26pe0zqFTzTSy-SfClXb2Eo">
