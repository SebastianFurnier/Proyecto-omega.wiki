This is a guide for building this project in your local enviromment.

## Requirements
- Java 17 or higher.
- MySql.

# Set up dev environment
(We recommend using Wamp Server to manage the database.
You can visit [WampServer](https://wampserver.aviatechno.net/) to download the latest version.)

- Create an empty database.
- Clone this project.
- Navigate to src/main/resources/application.properties and configure:

    - spring.datasource.url = jdbc:mysql://localhost:3306/ (your database's name) ?serverTimezone=UTC
    - spring.datasource.username = (your user database)
    - spring.datasource.password = (Your database password)

-Go to src/main/resources and create a file called "email.properties". Configure it with two properties:
    
    - email.username= (Your email adress).
    - email.password= (Generate an app password here)
If Using gmail, you should go to [My account](https://myaccount.google.com/) and eable 2-step authentication and configure a new app password.

Now you should be able to run the project.