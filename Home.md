# Hibernate E-Portfolio Tutorial:

In order to do this tutorial you need serveral things to have installed on your pc.
- An IDE that can handle Maven Project (I will use Eclipse)
- MySQL Workbench, you can skip through the installation, just remember your root password

    [Download MySQL](https://dev.mysql.com/downloads/installer/)

If you need help with your MySQL installation you can look up here, it's from antoher E-Portfolio:
[Installtion help for MySQL](https://github.com/Marv1104/E-Portfolio-MySQL/blob/master/Ressources/MySQL_Installation.pdf)


With these programms you are ready to do the tutorial

# Tutorial
## Configure the Database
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

For now we can leave the MySQL Workbench behind and switch to Eclipse (or any other IDE).
I have provided you with an demo, so please import that demo into your IDE.


## Working in the IDE
First we will have a short look on which classes I have given to your.
- `Auto.java`   This class is your Object that you want to store in your Database. The attributes in this class represent the columns in the Database. (We don't need to touch this class anymore)
- `Auto.hbm.xml` This class is need for Hibernate. This is how Hibernate maps the attributes in the columns. This file looks always the same no matter which database you use. There is also a number of tools to generate the mapping automatically (XDoclet, Middlegen and AndroMDA). (We don't need to touch this class anymore)
- `hibernate.cfg.xml` This class configure Hibernate, for example how to set up the connection and which database we are connection to.
- `ManageAuto.java` This class is our main class. Here we are managing all our cars and work with the database.

### pom.xml
To implement hibernate in our project we need to edit the `pom.xml`.
So paste this code right before `</project>`

`    <dependencies>
        <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>5.3.7.Final</version>
        </dependency>
	<dependency>
    	<groupId>mysql</groupId>
    	<artifactId>mysql-connector-java</artifactId>
    	<version>8.0.11</version>
	</dependency>
</dependencies>`

![Insert the code in your pom.xml](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/pom.JPG)

With that hibernate should automatically be downloaded into your project and your ready to configure it.

### hibernate.cfg.xml
So let's move on to the `hibernate.cfg.xml`:



Special thanks to Marvin Kubik