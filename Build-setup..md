This is a guide for building this project in your local enviromment.

## Requirements
- Java 17 or higher.
- MySql.

# Set up dev enviroment
(We recommend use Wamp Server to administrate the database.
You can visit [WampServer](https://wampserver.aviatechno.net/) to download latest version.)

- Create an empty database.
- Clone this project.
- Go to src/main/resources/application.properties and configure:

    - spring.datasource.url = jdbc:mysql://localhost:3306/ (your database's name) ?serverTimezone=UTC
    - spring.datasource.username = (your user database)
    - spring.datasource.password = (Your password database)

-Go to src/main/resources and create a file called email.properties. You should configure it with two properties:
    
    - email.username= (Here you should write your email).
    - email.password= (Here you should generate a password for applications)
Using gmail, you should go to [My account](https://myaccount.google.com/) and activate 2 steps autenticate and configure a new app passwords.

Now you should be able to run the project.