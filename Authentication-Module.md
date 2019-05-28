### System keys and admin login

The authentication module handles all the users across all the counties (tenants). It also handles the authorization keys for the services to connect to the PAYT Platform. The files are ready for usage as a demo, but in order to put into production some changes have to be made. Whether the Makefile or Dockefile is used to deploy the system, admin password and service keys have to be defined and added to the database. In order to do that, when the system starts for the first time, the 'auth' module creates those entries in the database (see line 94-97 in auth.py). The advice is when putting into production to change not only the values there, but also in the Makefile or Dockerfile, so that the services can connect to the RabbitMQ instance.

### Failed logins logging

In order to prevent excessive login attempts to discover passwords, the authentication module does count and register all failed login attempts for each user. When the number of failed login hits 5, the user is blocked for 5 minutes. If the user continues to enter the wrong password the block time will increase and by the 15th attempt the user is banned and has to be reset manually by a system administrator.

### Database

The database that supports the authentication module is made by the tables: Users, Roles, Services, Customers, Countyadmins, Validation Status, Banned Users, Failed Logins, Policies and Functions.

Here is the diagram of the authentication database.
![](https://github.com/life-payt/paytportal/blob/master/diagrams/auth_db.png)


