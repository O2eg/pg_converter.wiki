This page shows the basic logic of packet processing. Common logic and handling exceptions is implemented in the `worker_db_func` method of `DBCCore` [class](https://github.com/masterlee998/db_converter/blob/master/dbccore/dbccore.py) and in local function `steps_processing`, which calls the `execute_step` or `execute_ro_step` method depending on the type of package (read-only or any other type).


```python
class DBCCore:
    # ...
    @threaded
    def worker_db_func(self, thread_name, db_conn_str, db_name, packet_name, read_only):
        # ...
        while do_work:
            do_work = False
            try:
                        # ...
			def steps_processing(run_once=False):
                            # ...
			th_result, exception_descr, do_work = steps_processing()
                        # ...
```

&nbsp;
<p align="center">
<a href="https://github.com/masterlee998/db_converter/blob/master/doc/dbc_logic_processing.png" target="_blank">
  <img src="https://github.com/masterlee998/db_converter/blob/master/doc/dbc_logic_processing.png">
</a>
</p>
&nbsp;
