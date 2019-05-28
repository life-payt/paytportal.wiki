This module can be instantiated several times and adapted for each use case. Besides adapting the database and statistics that are shown to the several interfaces, there are other sub modules that can be implemented. They have already a base, just need to be finished for the desired purpose, namely the file parser, data worker and data exporter.

#### File Parsers

In the first real world use case, the municipality staff entered all bill information and client information through excel files. Therefore there is an upload window for uploading bills and a list of users. If you decide to use it, the only change to be made are to the headers it has to parse, both in the files csv_001.py and ss_001.py which are located in the file_parser folder.

#### Data Worker

The Data Worker located in the data_workers folder can handle API requests and insert its data to the payt database. It uses the functions in the dbfuncs.py file. In order to make this work, the base URL need to be defined in the docker-compose file or in the Makefile, depending on what is used to deploy. To make a request, the _get_data() function accepts the 'path' argument that indicates the API path it is requesting.

#### Data Exporter

The project has an open data portal served by the Ckan open source data portal software. The data exporter need the Ckan URL provided via the docker-compose file or Makefile.

#### Database diagram

![](https://github.com/life-payt/paytportal/blob/master/diagrams/payt_db.png)