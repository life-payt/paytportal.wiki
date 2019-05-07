## General Information

![](https://github.com/life-payt/paytportal/blob/master/diagrams/general_diagram.png)

### Core modules

The 2 main modules, 'auth' and tenant, communicate through the RabbitMQ instance, therefore messages. Those messages are handled by the yaasc module, which implements the RabbitMQ methods with the asyncio library (https://docs.python.org/3/library/asyncio.html). Therefore in order to make calls of functions from any module, they have to be registered when starting it through the method 'register' whithin each module. This happens right before the instance connects to the communication module by calling for example:

'await self._payt_client.register("payt.auth.payt_login", self.payt_login)'

This make the method 'payt_login' available for other modules to call via RabbitMQ and asyncio with the string 'payt.auth.payt_login'.

Therefore in order to make any method unaccessible or otherwise, this call has to be either deleted or added to the '_on_payt_connect()' method, otherwise it will not work.

Each module has its own database, applying a multitenancy concept. For each module there is a database handler called 'dbfuncs.py' in a separate folder. This modules make calls to the PostgreSQL database and the queries are build with the strings declared in the queries.py file and the 'aiopg' library which can sanitize input for avoiding SQL Injection attacks.

### Web applications

There are 2 web