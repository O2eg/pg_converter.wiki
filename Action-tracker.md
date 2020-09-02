When the database conversion (migration) is started for the first time, four tables are created in the target database containing information about all applied `packets`, their `steps` and `actions`. This allows to save state of the applied `packets` and their statuses, and also allows to resume migrations in case they were interrupted abnormally or stopped by operator.


<p align="center">
  <img src="https://github.com/masterlee998/db_converter/blob/master/doc/dbc_action_tracker.png">
</p>
