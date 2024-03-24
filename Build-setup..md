This is a guide for building this project in your local enviromment.

## Requirements
- Java 17 or higher.
- MySql.
- Maven.

# Set up dev environment
(We recommend using Wamp Server to manage the database.
You can visit [WampServer](https://wampserver.aviatechno.net/) to download the latest version.)

- Create an empty database.
- Clone this project.
- Navigate to src/main/resources/application.properties and configure:

    - spring.datasource.url = jdbc:mysql://localhost:3306/ (your database's name) ?serverTimezone=UTC
    - spring.datasource.username = (your user)
    - spring.datasource.password = (Your password)

Go to the main folder of your project and create a file called "credentials.txt". Configure it with these properties:

- key="your key"
- email="your email"
- email_password="your password for apps"

The key in this file is used to generate JWT tokens and can be any string you want.
If Using gmail, you should go to [My account](https://myaccount.google.com/) and enable 2-step authentication and configure a new app password.

This file is intended for local use only and should not be pushed to your repository. In this repository, we utilize GitHub Secrets to store this data. By using GitHub Actions, we generate the credentials.txt file and copy it to the Docker Container before pushing it to DockerHub.

## Configure database
To work with the API, you need an admin account. You must manually create an account in your database.

## Configure DockerHub (optional)

To push the main branch to DockerHub with every commit, use the main.yml file located in Proyecto-omega/.github/workflows. To do this, you must configure these Secrets:

- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN
- EMAIL
- EMAIL_PASSWORD
- JWT_KEY

## Make test.

When the app is running locally, you should test it using Postman with the collection located in the root folder, named "Back postman-collection".

In this collection, you should set up two environment variables: {{server}} and {{token}}. 
- The {{server}} variable is configured with the URL of the backend server. You must change it to "localhost" for local testing.
- Configure the {{token}} variable with the response from the admin login.

Now you should be able to run the project.