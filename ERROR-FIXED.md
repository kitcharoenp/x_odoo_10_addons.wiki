### Billed Quantity = 0.00
* check the product.uom **Rounding Precision**


### ERROR: could not obtain lock on row in relation "ir_cron"
```
max_cron_threads = 1
```

### Killing idle transactions automatically
**idle_in_transaction_session_timeout (integer)** see in [Client Connection Defaults](https://www.postgresql.org/docs/9.6/static/runtime-config-client.html)

Terminate any session with an open transaction that has been idle for longer than the specified duration in milliseconds. This allows any locks held by that session to be released and the connection slot to be reused; it also allows tuples visible only to this transaction to be vacuumed. See Section 24.1 for more details about this.

The default value of 0 disables this feature.

[A look at PostgreSQL 9.6 – Killing idle transactions automatically](http://blog.dbi-services.com/a-look-at-postgresql-9-6-killing-idle-transactions-automatically/)
The default value of idle_in_transaction_session_timeout is 0, which means disabled:
```
[postgres] > show idle_in_transaction_session_timeout;
 idle_in_transaction_session_timeout 
-------------------------------------
 0
(1 row)
```
set it to one minute…
```
[postgres] > alter system set idle_in_transaction_session_timeout='1min';
ALTER SYSTEM
```
### `ir.ui.view.write()` with unknown fields: **`load_xmlid`**
In manifest file place the filter view before action_window which call
filter xml.
```
...
'data': [
	'views/x_vehicle_odometer_filter_view.xml',
        'actions/x_vehicle_odometer_act_window.xml',
        'views/x_vehicle_odometer_form_view.xml',
...
```

### [Queries to mail_message are slow](https://github.com/odoo/odoo/issues/6733)
