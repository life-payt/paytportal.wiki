## General Information

![](https://github.com/life-payt/paytportal/blob/master/diagrams/general_diagram.png)

### Core modules

The 2 main modules, 'auth' and tenant, communicate through the RabbitMQ instance, therefore messages. Those messages are handled by the yaasc module, which implements the RabbitMQ methods with the asyncio library (https://docs.python.org/3/library/asyncio.html). Therefore in order to make calls of functions from any module, they have to be registered when starting it through the method 'register' whithin each module. This happens right before the instance connects to the communication module by calling for example:

'await self._payt_client.register("payt.auth.payt_login", self.payt_login)'

This make the method 'payt_login' available for other modules to call via RabbitMQ and asyncio with the string 'payt.auth.payt_login'.

Therefore in order to make any method unaccessible or otherwise, this call has to be either deleted or added to the '_on_payt_connect()' method, otherwise it will not work.

Each module has its own database, applying a multitenancy concept. For each module there is a database handler called 'dbfuncs.py' in a separate folder. This modules make calls to the PostgreSQL database and the queries are build with the strings declared in the queries.py file and the 'aiopg' library which can sanitize input for avoiding SQL Injection attacks.

### Web application

The Web application is divided into 3 main types of interfaces: administration interface, staff/county interface and user interface. Out of the 3 both staff and user interface are the ones that can be adapted to specific needs by adding more views or features.

#### Administration Interface

This interface provides the tools to manage users, services and access control to every object in the database's. More on access control here. The administrator should not have access to more sensible information, only username, county to which it belongs and last access date. The administrator has also the ability to reset manually a user's password by generating a new Masterkey to reactivate a user's account. This is only used if the user looses both, password and masterkey, for logging in and restoring its password.

There is also an interface for managing services, giving the administrator the ability to monitor, stop or start new tenant instances (assuming they are ready to work for the giving county).

The management of the access control is also made by the administrator. By default, everything is set to public and after the first start, the administrator shall set the policies for each data object according to each organization's privacy policy. Another option, rather than the administrator to set everything after the first start, is to write all policies to the functions file.

#### Staff Interface

This is the interface designed for the staff members of the municipality, where it is possible to view a list of clients and manage the id cards to access the containers. It also possible to list all PAYT containers and see its usage statistics. Besides the management features it also shows statistics about the PAYT usage and issued bills.

#### User Interface

The User Interface is the most used one, or at least with the most users. Each user will be presented with its own usage statistics per month and bills. It is possible to one user have several addresses.