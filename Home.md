# Hibernate E-Portfolio Tutorial:

In order to do this tutorial you need serveral things to have installed on your pc.
- An IDE that can handle Maven Project (I will use Eclipse)
- MySQL Workbench, you can skip through the installation, just remember your root password

    [Download MySQL](https://dev.mysql.com/downloads/installer/)

If you need help with your MySQL installation you can look up here, it's from antoher E-Portfolio:
[Installtion help for MySQL](https://github.com/Marv1104/E-Portfolio-MySQL/blob/master/Ressources/Installation/MySQL_Installation.pdf)


With these programms you are ready to do the tutorial

# Tutorial
## Configure the Database
Connect to your local Database.
First we need to create a new schema, so in the MySQL Workbench create a new Schema and name it like you want("autoschema").

![Create a new Schema](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/newschema.jpg)

Double click on your create schema, so the query will run in the schema.

Copy the command in to your query. This will create a new Table with serveral columns.

```sql
create table Auto (
   id INT NOT NULL auto_increment,
   marke VARCHAR(20) default NULL,
   model  VARCHAR(20) default NULL,
   leistung     INT  default NULL,
   farbe  VARCHAR(20) default NULL,
   PRIMARY KEY (id)
);
```

Then run the query!

![Create a table](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/createtable.jpg)

For now we can leave the MySQL Workbench behind and switch to Eclipse (or any other IDE).
I have provided you with an demo, so please import that demo into your IDE.

[Hibernate-Tutorial Project](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/hibernatetutorial.zip)


## Working in the IDE
First we will have a short look on which classes I have given to your.
- `Auto.java`   This class is your Object that you want to store in your Database. The attributes in this class represent the columns in the Database. (We don't need to touch this class anymore)
- `Auto.hbm.xml` This class is need for Hibernate. This is how Hibernate maps the attributes in the columns. This file looks always the same no matter which database you use. There is also a number of tools to generate the mapping automatically (XDoclet, Middlegen and AndroMDA). (We don't need to touch this class anymore)
- `hibernate.cfg.xml` This class configure Hibernate, for example how to set up the connection and which database we are connection to.
- `ManageAuto.java` This class is our main class. Here we are managing all our cars and work with the database.

### pom.xml
To implement hibernate in our project we need to edit the `pom.xml`.
So paste this code right before `</project>`

```xml
    <dependencies>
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
</dependencies>
```

![Insert the code in your pom.xml](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/pom.JPG)

With that hibernate should automatically be downloaded into your project and your ready to configure it.

### hibernate.cfg.xml
So let's move on to the `hibernate.cfg.xml`:

In these config we need to fill in some smaller thing.
Hibernate need to communicate the right driver, so we fill in:

```java
<property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
```

In the connection url you need to fill in the name of your schema. Or the webadrress of the database. In our case it should work fine. The additional attributes at the url, are to prevent some problems i had with diffrent timezones.
Lastly you need to fill in your credentials.

![Hibernate Configuration](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/hibernateconfig.JPG)

### ManageAuto.java

So what's about this class?
After you made this tutorial you can play in here with the database connection, try and error, test and understand Hibernate.

I provided you for that serveral methods. At the example of the `addAuto` method I will show you how to set up a hibernate connection.

But first we need to configure the Sessionfactory, from which we start each session to the database.
So put in at the top of the main method this:

```java
Configuration cfg = new Configuration();
cfg.configure("hibernate.cfg.xml");
factory = cfg.buildSessionFactory();
```

With this code we tell the session manager to use our hibernate config and through that to use out Automapping.

No we go on to the `addAuto` method, with this method the Java Object Auto should be saved in our database.
There for the method recieves all attributes of the "Auto".

![Method AddAuto](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/addautoleer.JPG)

First we need to open a Session. A session is the time where we have a connection to our database. Through the `Session `we can do serveral `Transaction`. A Transaction can be any SQL statement like (update, delete, read, write).
Also we create a variable to save the AutoID, which is the primary key in our database. We need this to update this dataset in the future.
```java
Session session = factory.openSession();
Transaction tx = null;
Integer autoID = null;
```

After that we now `try` to start the transaktion `tx = session.beginTransaction();`
Now we create a new Object Auto with the given attributes. We will then save the auto with the session and save his primary key.
```java
Auto auto = new Auto(marke, model, leistung, farbe);
autoID = (Integer) session.save(auto);
tx.commit();
```

After that we have to commit the transaction, the changes are now written in to the database.
We have to `catch` if there is a problem while commiting and `rollback` the transaktion.
```java
catch (HibernateException e) {
	if (tx != null)
		tx.rollback();
	e.printStackTrace();
} finally {
	session.close();
}
```

`Finally` we can close the session, and `return` the `AutoID`.


![Method AddAuto](https://github.com/Chsldz/Hibernate-EPortfolio/blob/master/resources/addauto.JPG)

For your info you can create your own SQL statement as a string and then query them with `
			session.createSQLQuery(queryString);`. 

### That's it you saved the Auto into your database! All the other methods are build in the same way so you can now run the application and test if it works!!!


Special thanks to Marvin Kubik