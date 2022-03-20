## March 20th 2022 - Bluetooth Timeout Property Added

The following property has been added to support unit testing.

blueTooth.timeout=0

## March 5th 2022 - Pull of configuration data completed.

Synchronization of configuration tables: Measures Types, Process, Styles from remote host implemented. Refer to data synchronization section of the Wiki for details.

## February 12th 2022 - Database Synchronization Update, Delete completed

Refer to data synchronization section of the Wiki for details.

## December 21st 2021 - Database Synchronization Update, Delete work in progress

Remote Synchronization Update and Delete implemented for Process and Measuretype tables. Synch Token field added to other tables. Delete UI
improvements. Be sure to have the following set in application.properties to automatically update database tables. Field dbSynchToken will be added.

spring.jpa.hibernate.ddl-auto=update

## October 3rd 2021 - User forgot password implemented

This version a new reset token table is created. Be sure to have the following set in application.properties to automatically create the new database table.

spring.jpa.hibernate.ddl-auto=update

## September 25th 2021 - New User Email Validation

This version adds email and validated field to the user table. A new verification token table is also created. Be sure to have the following set in application.properties to automatically update the database schema.

spring.jpa.hibernate.ddl-auto=update

### eMail Settings

The following have been added to application.properties file to configure an email account for the application. Be sure to enable "Less Secure App Access" on your mail account. When deploying to Heroku variables may be used to configure credentials.

* spring.mail.host=smtp.gmail.com
* spring.mail.port=587
* spring.mail.properties.mail.smtp.auth=true
* spring.mail.properties.mail.smtp.starttls.enable=true
* '#	Local Settings'
* spring.mail.username=mailid@gmail.com
* spring.mail.password=mailpassword
* '#	Heroku Settings'
* #spring.mail.username=${EMAIL_USERNAME}
* #spring.mail.password=${EMAIL_PASSWORD}

## August 21st 2021 - Password Encryption

User password encryption/hashing implemented. Old passwords will no longer work. This is a standard security recommendation for any project. Use the following procedure to create/migrate passwords.

### Create Default Admin Password

If a password with the Name "ADMIN" exist it should be deleted. Use the Application UI or Database tools to delete this user.

Set the following application property to true prior to building and running the application. This will create a user with an id of "ADMIN" and a password of "admin".

testdata.createAdmin=true

Login as ADMIN and create or update user passwords. Set the following application property to false and rebuild the application.

testdata.createAdmin=false

This procedure may be used to rescue an Admin user at any time.

### Provide Application Password for Data Synchronizing to another instance

The application can no longer read the password from the database to synchronize data. Set the following application property to synchronize application data to another instance.

dataSynch.apiPassword=password
