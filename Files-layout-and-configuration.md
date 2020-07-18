Directories descriptions:

* **actiontracker** - packet (package) deployment tracking module (create and manage of `dbc_packets`, `dbc_steps`, `dbc_actions` and `dbc_locks` tables)
* **conf** - directory with configuration files `db_converter.conf` and `db_converter_test.conf`
* **dbccore** - threads management and packet execution logic
* **matterhook** - module for interaction with `mattermost`
* **packets** - contains packages whose names are specified in the parameter `--packet-name`
* **psc** - auxiliary modules for working with logs and database
* **tests** - contains unit tests
* **log** - deployment logs. A separate file will be created for each package and database.


<p align="center">
  <img src="https://github.com/masterlee998/db_converter/blob/master/doc/files_layout.png">
</p>

The configuration file `db_converter.conf` can contain connection strings for all servers. This allows to centrally manage migrations from a single host.
There is also a separate configuration file for tests `db_converter_test.conf`.


`db_converter.conf` consists of the following sections:

* `[databases]` - list of databases with connection strings. Databases names (aliases) must be unique
* `[main]` - section contains the main parameters of the db_converter
* * `application_name` is the name of the application connected to database. This value is automatically postfixed with the name of the runned packet.
