# Under Construction

## August 21st 2021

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
