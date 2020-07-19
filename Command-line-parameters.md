About usage modes read [here](https://github.com/masterlee998/db_converter#usage-modes).


<p align="center">
  <img src="https://github.com/masterlee998/db_converter/blob/master/doc/args.png">
</p>


In all deployment modes two parameters are mandatory: `--packet-name` and `--db-name`.

Ways to list target databases:

```bash
--db-name=my_db_01	# deployment on the specified database only
--db-name=my_db_01,my_db_02	# deployment on the listed databases
--db-name=my_db_0*	# deployment on databases matching mask
--db-name=ALL		# deployment will be carried out on all databases specified in the [databases] section of db_converter.conf file
--db-name=ALL,exclude:my_db_01,my_db_02		# deployment on all databases except those listed after ",exclude:"
--db-name=ALL,exclude:my_db_0*			# deployment on all databases except those matching the mask "my_db_0*"
--db-name=ALL,exclude:my_db_0*,my_db_10		# deployment on all databases except those matching the mask "my_db_0*" and except "my_db_10"
```

By default, conversion is performed in parallel (asynchronous) on all specified databases. In some cases, sequential execution in the specified order is required. To do this use the `--seq` key.

Additional options that can be used with `--db-name` and `--packet-name` (one of the following):

* `--status`
* `--force`
* `--wipe`
* `--stop`
* `--seq`
* `--list`

