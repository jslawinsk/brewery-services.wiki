# In Progress
* Feature to pull configuration data from a remote host. Synchronize configuration tables: Measures Types, Process, Styles from remote host.

# To Do:
* AI Module to predict future measurement data
* Angular Modules to present Bluetooth process

# Done
* Bluetooth interface to to receive data from temperature controller
* CRUD UI Web layer
* Choose and implement a DB, PostgreSQL implemented
* Ability to add data to another instance running in the cloud. The data relay will be curated data to reduce DB space and costs. Data will also be sent in bulk.
* Charts and analytics
* Add charting attribute (min value, max value, Gauge Type) to Measurement Type Object. Dynamically create Dashboard based on measurement type settings.
* Cloud deployment, Deployed to Heroku
* API Security
* Authentication for Users and Admins
* Deployment to Raspberry Pi
* Delete Data after Synch
* Spring Actuator
* Automated testing,unit testing added. Code coverage initially at 81%.
* Improve UI
* Feature to delete duplicate measurement data, data with the same value as the previous entry.
* When deleting a Batch all associated measurement data is also deleted.
* WiFi Sensor interface
* Password encryption at rest.
* User id and password maintenance, forgot password, new user setup flows, email validation.
* Ability to synchronize update and delete of data to another instance running in the cloud or remote host. Account for source and target databases are not necessarily of the same type i.e., H2 -> PostgreSQL. Primary key may also differ. Multiple hosts may also deliver data to a single instance.