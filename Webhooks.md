# SPONT WEBHOOKS
Next to the API,
you can also configure Spont to sent a web hook. This can be done for the objects:
* Accounts
* Orders
* Products
* Categories

You can use the following events to trigger a webhook:
* Create
* Update
* Delete

## Output 
Below an example of the calls you can expect:

### Product - create

`````
[identifier] => Products
[action] => Create
[object] => {"creation_date":1542888509,
              "modified_date":1542888509,
              "category_id":"16",
              "name":" Cola",
              "barcode":"8936724970987134",
              "price":"1",
              "price_incl":"1.21",
              "vat_level":"21",
              "is_dynamic_price":0,
              "stock":"10",
              "stock_attribute":"0",
              "has_stock":1,
              "is_stock_attribute":0,
              "time_limit":"0",
              "description":"Coca cola ",
              "ledger_twinfield":"",
              "ledger_exact":"",
              "is_deleted":0,
              "is_special":0,
              "is_sample":0,
              "is_hidden":0,
              "hidden_type":"",
              "order_number":"1",
              "creation_date":"1542888198",
              "modified_date":1542888383}
`````

### Product - update

`````
[identifier] => Products
[action] => Update
[object] => {"id":"65",
              "category_id":"16",
              "name":" Cola",
              "barcode":"8936724970987134",
              "price":"1",
              "price_incl":"1.21",
              "vat_level":"21",
              "is_dynamic_price":0,
              "stock":"10",
              "stock_attribute":"0",
              "has_stock":1,
              "is_stock_attribute":0,
              "time_limit":"0",
              "description":"Coca cola ",
              "ledger_twinfield":"",
              "ledger_exact":"",
              "is_deleted":0,
              "is_special":0,
              "is_sample":0,
              "is_hidden":0,
              "hidden_type":"",
              "order_number":"1",
              "creation_date":"1542888198",
              "modified_date":1542888383}
`````

### Product - delete

`````
[identifier] => Products
[action] => Delete
[object] => {"id":"65",
              "is_deleted":1,
              "name":" Cola",
              "category_id":"16",
              "modified_date":1542888411}
`````

### Order - create

`````
[identifier] => Orders
[action] => Create
[object] => {"creation_date":1542886680,
              "modified_date":1542886680,
              "order_date":1542886680,
              "paid_date":"",
              "shop_id":"1",
              "account_id":"",
              "user_id":"1",
              "device_id":"3",
              "shift_id":"1",
              "table_id":"",
              "table_spot":"",
              "twinfield_id":"",
              "twinfield_status":"",
              "exact_id":"",
              "exact_status":"",
              "code":"20180000202",
              "email":"",
              "title":"",
              "order_label":"",
              "identifier":"",
              "vat_amount":0,
              "discount":0,
              "discount_amount":0,
              "balance_amount":0,
              "subtotal":0,
              "subtotal_excl":0,
              "total":0,
              "total_excl":0,
              "paid_amount":0,
              "cash_refund":0,
              "no_items":0,
              "no_cards":0,
              "payment_type":"",
              "payment_label":"",
              "pin_error":"",
              "status":"D",
              "note":"",
              "custom_payment":"",
              "is_revenue":0,
              "is_locked":0,
              "is_deleted":0,
              "pin_receipt":"",
              "account_xml":"",
              "send_email":0,
              "app_status":"D",
              "is_credit":0,
              "parent_id":0,
              "mollie_id":"",
              "mollie_status":"",
              "transaction_id":"",
              "is_customer":0,
              "pickup_time":0,
              "tip_fee":0,
              "exact_error":"",
              "twinfield_error":"",
              "pin_status":"",
              "ctep_identifier":"",
              "id":"202"}

`````

### Order - update

`````
[identifier] => Orders
[action] => Update
[object] => {"success":true,
              "errors":[],
              "order":{"id":"202",
              "shop_id":"1",
              "account_id":"0",
              "user_id":"1",
              "device_id":"3",
              "table_id":"0",
              "table_spot":"0",
              "shift_id":"1",
              "code":"20180000202",
              "identifier":"",
              "order_label":"km",
              "discount":"10",
              "discount_amount":7.9,
              "balance_amount":"0.00",
              "vat_amount":12.34,
              "status":"S",
              "pin_status":"",
              "total":71.1,
              "subtotal":79,
              "total_excl":58.76,
              "subtotal_excl":65.29,
              "paid_amount":"0.00",
              "cash_refund":"0.00",
              "payment_type":"",
              "payment_label":"",
              "pin_error":"",
              "title":"km",
              "email":"",
              "note":"",
              "pin_receipt":"",
              "account_xml":"",
              "custom_payment":"",
              "no_items":1,
              "no_cards":"0",
              "is_revenue":"1",
              "is_deleted":"0",
              "send_email":"0",
              "order_date":"1542886680",
              "paid_date":"0",
              "twinfield_status":"",
              "twinfield_id":"",
              "exact_status":"",
              "exact_id":"",
              "is_locked":"0",
              "is_credit":"0",
              "parent_id":"0",
              "app_status":"S",
              "mollie_id":"0",
              "mollie_status":"",
              "transaction_id":"",
              "is_customer":"0",
              "pickup_time":"0",
              "tip_fee":"0.00",
              "exact_error":"",
              "twinfield_error":"",
              "creation_date":"1542886680",
              "modified_date":1542886796,
              "ctep_identifier":""},
              "account":null,
              "table":null,
              "items":{"331":{"id":"331",
              "order_id":"202",
              "product_id":"43",
              "category_id":"16",
              "user_id":"1",
              "parent_id":"0",
              "title":"Daily Paper trui ",
              "quantity":"1.00",
              "production_quantity":"0.00",
              "price":"79.00",
              "price_excl":"65.29",
              "price_total":79,
              "discount":"0.00",
              "discount_price":0,
              "total_discount":71.1,
              "total_discount_excl":58.76,
              "subtotal":79,
              "total":79,
              "vat":"21.00",
              "vat_amount":12.34,
              "total_excl":65.29,
              "subtotal_excl":65.29,
              "note":"",
              "production_print":"0",
              "is_deleted":"0",
              "is_special":"0",
              "is_credit":"0",
              "is_credited":"0",
              "is_hidden":"0",
              "hidden_type":"",
              "creation_date":"1542886781",
              "modified_date":1542886796,
              "product_name":"Daily Paper trui ",
              "is_stock_attribute":"0",
              "has_stock":"1",
              "stock":"19",
              "attributes":{"63":{"id":"63",
              "order_id":"202",
              "order_item_id":"331",
              "attribute_id":"49",
              "title":"Kleur",
              "value":"",
              "type":"L",
              "is_track":"0",
              "is_default":"0",
              "active":"0",
              "options":"##Rood#0#0##Zwart#0#0##Groen#0#0##Grijs#0#0##",
              "price":"0.00",
              "price_excl":"0.00",
              "total":"0.00",
              "total_excl":"0.00",
              "is_deleted":"0",
              "is_credit":"0",
              "creation_date":"1542886781",
              "modified_date":"1542886781",
              "amount":"0.00",
              "amount_incl":"0.00"}}}},
              "product":null,
              "productAttributes":null,
              "options":null,
              "inventory":{"bAllowBacklog":false,
              "bNotify":true,
              "notifyLimit":"3"},
              "companySecurity":{"id":"1",
              "lock_pin":"5",
              "auto_delete":"0",
              "is_validate":"1",
              "is_lock":"1",
              "is_deleted":"0",
              "last_clean_date":"1533298986",
              "default_print":"N",
              "default_payment":""},
              "prev_account_id":"0",
              "prev_table_id":"0"}

`````

### Order - delete

`````
[identifier] => Orders
[action] => Delete
[object] => {"order":{"id":"201",
              "shop_id":"1",
              "account_id":"0",
              "user_id":"1",
              "device_id":"3",
              "table_id":"0",
              "table_spot":"0",
              "shift_id":"1",
              "code":"20180000201",
              "identifier":"",
              "order_label":"tgf",
              "discount":"0.00",
              "discount_amount":"0.00",
              "balance_amount":"0.00",
              "vat_amount":"13.71",
              "status":"S",
              "pin_status":"",
              "total":"79.00",
              "subtotal":"79.00",
              "total_excl":"65.29",
              "subtotal_excl":"65.29",
              "paid_amount":"0.00",
              "cash_refund":"0.00",
              "payment_type":"",
              "payment_label":"",
              "pin_error":"",
              "title":"tgf",
              "email":"",
              "note":"",
              "pin_receipt":"",
              "account_xml":"",
              "custom_payment":"",
              "no_items":"1",
              "no_cards":"0",
              "is_revenue":"1",
              "is_deleted":"0",
              "send_email":"0",
              "order_date":"1542885968",
              "paid_date":"0",
              "twinfield_status":"",
              "twinfield_id":"",
              "exact_status":"",
              "exact_id":"",
              "is_locked":"0",
              "is_credit":"0",
              "parent_id":"0",
              "app_status":"S",
              "mollie_id":"0",
              "mollie_status":"",
              "transaction_id":"",
              "is_customer":"0",
              "pickup_time":"0",
              "tip_fee":"0.00",
              "exact_error":"",
              "twinfield_error":"",
              "creation_date":"1542885968",
              "modified_date":"1542886680",
              "ctep_identifier":"",
              "display_date":"22-11-2018 12:26",
              "accountName":"",
              "accountBalance":0,
              "accountDiscount":0,
              "tableName":"",
              "customerId":null,
              "createdBy":"Admin"},
              "items":[{"id":"330",
              "order_id":"201",
              "product_id":"43",
              "category_id":"16",
              "user_id":"1",
              "parent_id":"0",
              "title":"Daily Paper trui ",
              "quantity":"1.00",
              "production_quantity":"0.00",
              "price":"79.00",
              "price_excl":"65.29",
              "price_total":"79.00",
              "discount":"0.00",
              "discount_price":"0.00",
              "total_discount":"79.00",
              "total_discount_excl":"65.29",
              "subtotal":"79.00",
              "total":"79.00",
              "vat":"21.00",
              "vat_amount":"13.71",
              "total_excl":"65.29",
              "subtotal_excl":"65.29",
              "note":"",
              "production_print":"0",
              "is_deleted":"0",
              "is_special":"0",
              "is_credit":"0",
              "is_credited":"0",
              "is_hidden":"0",
              "hidden_type":"",
              "creation_date":"1542886598",
              "modified_date":"1542886598",
              "description":"Daily Paper trui ",
              "productName":"Daily Paper trui ",
              "options":[{"id":"62",
              "order_id":"201",
              "order_item_id":"330",
              "attribute_id":"49",
              "title":"Kleur",
              "value":"",
              "type":"L",
              "is_track":"0",
              "is_default":"0",
              "active":"0",
              "options":"##Rood#0#0##Zwart#0#0##Groen#0#0##Grijs#0#0##",
              "price":"0.00",
              "price_excl":"0.00",
              "total":"0.00",
              "total_excl":"0.00",
              "is_deleted":"0",
              "is_credit":"0",
              "creation_date":"1542886598",
              "modified_date":"1542886598"}]}],
              "vat":{"21":13.71},
              "options":[]}

`````
              
### Categories - create

`````
[identifier] => Categories
[action] => Create
[object] => {"creation_date":1542887014,
              "modified_date":1542887014,
              "name":"Drinks",
              "order_number":1,
              "printer_type":"R",
              "vat_level":"6",
              "discount":"100",
              "no_products":0,
              "is_special":0,
              "is_all":0,
              "is_deleted":0,
              "is_sample":0,
              "show_kitchen":0,
              "ignore_in_turnover":0,
              "printers":[],
              "kitchen_devices":[],
              "id":"25"}
`````

### Categories - update

`````
[identifier] => Categories
[action] => Update
[object] => {"id":"16",
            "no_products":"7",
            "is_sample":0,
            "modified_date":1542886921}
`````

### Categories - delete


`````
[identifier] => Categories
[action] => Delete
[object] => {"id":"25",
              "is_deleted":1,
              "modified_date":1542887052}
`````

### Account - create

`````
[identifier] => Accounts
[action] => Create
[object] => {"creation_date":1542887326,
              "modified_date":1542887326,
              "global_customer_id":"",
              "name":"Derk Janssen",
              "type":"",
              "email":"Derk@demo.com",
              "street":"Oudezijds Achterburgwal",
              "street_number":"20",
              "city":"Amsterdam",
              "state":"Noord-Holland",
              "country":"NL",
              "postalcode":"1012dv",
              "custom_value":"",
              "discount":"0",
              "balance":0,
              "active":1,
              "has_discount":0,
              "has_negative_balance":1,
              "exact_id":"",
              "twinfield_id":"",
              "is_deleted":0,
              "is_sample":0,
              "image":"",
              "id":"14",
              "image_url":"https:\/\/spontretail.spont.cash\/asset\/company\/images\/account_default.png"}
`````

### Account - update

`````
[identifier] => Accounts
[action] => Update
[object] => {"id":"13",
              "global_customer_id":"0",
              "name":"Derk",
              "type":"",
              "street":"Oudezijds Achterburgwal",
              "street_number":"20",
              "postalcode":"1012dv",
              "city":"Amsterdam",
              "state":"Noord-Holland",
              "country":"NL",
              "email":"flip@test.com",
              "custom_value":"",
              "balance":"0.00",
              "discount":"10",
              "active":1,
              "has_discount":1,
              "is_deleted":0,
              "is_sample":0,
              "exact_id":"",
              "twinfield_id":"",
              "has_negative_balance":0,
              "creation_date":"1542886879",
              "modified_date":1542887155}
`````

### Account - delete

`````
[identifier] => Accounts
[action] => Delete
[object] => {"id":"13",
              "is_deleted":1,
              "modified_date":1542887242}
`````