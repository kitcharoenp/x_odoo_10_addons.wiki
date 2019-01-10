### Search Read from one2many field

```
models.execute_kw(db, uid, password,
    'fleet.vehicle.log.fuel', 
    'search_read',
    [[
        ['vehicle_id', '=', [358,]],
    ]],
    {'fields': ['date', 'vehicle_id',  'purchaser_id', 'liter', 'amount', 'price_per_liter', 'odometer',],
     'limit': 5 
    }        
)
```