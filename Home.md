# Hibernate E-Portfolio Tutorial:

In order to do this tutorial you need serveral things to have installed on your pc.
- An IDE that can handle Maven Project (I will use Eclipse)
- MySQL Workbench, you can skip through the installation, just remember your root password

    [Download MySQL](https://dev.mysql.com/downloads/installer/)

If you need help with your MySQL installation you can look up here, it's from antoher E-Portfolio:
[Installtion help for MySQL](https://github.com/Marv1104/E-Portfolio-MySQL/blob/master/Ressources/MySQL_Installation.pdf)


With these programms you are ready to do the tutorial

# Tutorial
Connect to your local Database.
First we need to create a new schema, so in the MySQL Workbench create a new Schema and name it like you want("autoschema").

![Create a new Schema](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/newschema.jpg)

Double click on your create schema, so the query will run in the schema.

Copy the command in to your query. This will create a new Table with serveral columns.

`create table Auto (
   id INT NOT NULL auto_increment,
   marke VARCHAR(20) default NULL,
   model  VARCHAR(20) default NULL,
   leistung     INT  default NULL,
   farbe  VARCHAR(20) default NULL,
   PRIMARY KEY (id)
);`

Then run the query!

![Create a table](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/createtable.jpg)



Special thanks to Marvin Kubik