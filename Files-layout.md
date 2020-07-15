Directories descriptions:

* **actiontracker** - packet (package) deployment tracking module (create and manage of `dbc_packets`, `dbc_steps`, `dbc_actions` and `dbc_locks` tables)
* **conf** - directory with configuration files `db_converter.conf` and `db_converter_test.conf`
* **dbccore** - threads management and packet execution logic
* **matterhook** - module for interaction with `mattermost`
* **packets** - contains packages whose names are specified in the parameter `--packet-name`
* **psc** - auxiliary modules for working with logs and database
* **tests** - contains unit tests
* **log** - deployment logs. A separate file will be created for each package and database.
