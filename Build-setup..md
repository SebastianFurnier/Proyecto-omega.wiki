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

    - spring.datasource.url = jdbc:mysql://localhost:3306/ (name of your databse) ?serverTimezone=UTC
    - spring.datasource.username = (your user database)
    - spring.datasource.password = (Your password database)