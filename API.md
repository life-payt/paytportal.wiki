To implement the API, the Loopback.io Software was used. Loopback.io can create a fully-functional application with an API defined using the Swagger 2.0 specification. The Loopback application contained in this project implements the API only, although it is possible to add more functionality to it, like a support or manual web page for the API.

In order to configure the API to your needs, the important files to take into account are the JSON and JavaScript files contained in the folder /server-application/common/models/. The JSON file defines the model of data that it accepts, defining an endpoint in the API. There are already 4 models defined which cover the basic information that the PAYT databases hold.

Each of those models can be bound to a datasource which can be a database or just to memory. We opted to use MongoDB, but it is also compatible with other databases. For more info about the datasources supported by Loopback.io visit [this](https://loopback.io/doc/en/lb3/Defining-data-sources.html). To define the datasources you have to write them to file datasource.json in the folder /server-application/server/. To bind each data source to a model it has to be defined in file model-config.json, which is also contained in the folder /server-application/server/.

This application has the support for authentication, which is implemented with the models Users, Roles, ACL's and RoleMapping.

By default this API is accessible on localhost:3000.