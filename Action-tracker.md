When the database conversion (migration) is started for the first time, four tables are created in the target database containing information about all applied `packets`, their `steps` and `actions`. This allows to save state of the applied `packets` and their statuses, and also allows to resume migrations in case they were interrupted abnormally or stopped by operator.


<p align="center">
  <img src="https://github.com/masterlee998/db_converter/blob/master/doc/dbc_action_tracker.png">
</p>

The `dbc_packets` table consists of fields:

* `name` - the name of packet being executed
* `status` - packet status. Possible values:
* * `started` - the conversion for this package has been started, but not completed, i.e. may have been **interrupted** or is **in progress**
* * `exception` - an exception occurred during conversion
* * `done` - deployment completed successfully
* `dt` - date and time of the 1st start of conversion
* `packet_hash` - hash of all packet contents
* `meta_data` - jsonb format field to which the content of the `meta_data.json` file is written

The `dbc_steps` table consists of fields:

* `name` - sql file (step) name
* `packet_id` - foreign key to `dbc_packets.id`
* `status` - state of the `step`. Possible values:
* * `started` - transaction (step) is in progress
* * `exception` - an exception occurred while executing a transaction
* * `done` - transaction completed successfully
* `dt` - the date and time of the start of transaction, if the `step` has no placeholders
* `exception_descr` - description of the exception, if it happened during the `step` or `action`

The `dbc_actions` table consists of fields:

* `dt` - date and time of the `action`
* `packet_id` - foreign key to `dbc_packets.id`
* `step_id` - foreign key to `dbc_steps.id`
* `step_hash` - hash of the SQL query that was executed in database, i.e. with considering the substitution of the generator values, if any

The `dbc_locks` table consists of fields:

* `name` - the name of packet being executed
* `locked` - `true | false`. If deployment was interrupted abnormally, then it is necessary to release the lock using the `--unlock` option before redeployment.
* `dt` - date and time when the lock was created


If the `action` was **unsuccessful** (for example, a syntax error in a step), then the description of the exception will be written to `dbc_steps.exception_descr` and can be read using the `--status` key. Upon successful completion of the step, the field containing the description of the exception is cleared.

In addition to the statuses stored in the database, there are the following packet statuses:

```python
class PacketStatus(BasicEnum, Enum):
    DONE = 'done'             # stored in dbc_packets.status
    STARTED = 'started'       # stored in dbc_packets.status
    EXCEPTION = 'exception'   # stored in dbc_packets.status
    NEW = 'new'               # if record not exists in "dbc_packets" table
    UNKNOWN = 'unknown'       # if target DB is not found
```
