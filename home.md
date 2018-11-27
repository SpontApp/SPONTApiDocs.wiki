*This API is still in beta. To join the Beta Program, please request for access
by mailing to support@spont.cash.*

# SPONT REST API Documentation
SPONT REST APIs provide programmatic access to read, update and delete various
SPONT objects.  

The REST API is based on open standards and protected with HTTP Basic
authentication.
All responses are in JSON format.

It allows developers to seamlessly integrate SPONT accounts, orders and products
into their application.

### Authentication
SPONT REST APIs requires a valid API key to authenticate your request. You can
generate this after installing the API Application in your SPONT administration.

In your HTTP request header, use **api-key** parameter to specify the API key.  

### Create an API key
After creating an account on www.spont.cash, log in to your administration.
Then go to: Apps -> API -> Settings. Here you can generate your API KEY.

### Accounts API
| Method   | Description |
|----------|:------------|
| POST     | [Create a new account.](https://github.com/SpontApp/SPONTApiDocs/wiki/Account-create)                       |
| DELETE   | [Remove an existing account.](https://github.com/SpontApp/SPONTApiDocs/wiki/Account-delete)                 |
| GET      | [List existing accounts.](https://github.com/SpontApp/SPONTApiDocs/wiki/Account-get)                        |
| GET (id) | [Get information about an existing account.](https://github.com/SpontApp/SPONTApiDocs/wiki/Account-details) |
| PUT      | [Update an existing account](https://github.com/SpontApp/SPONTApiDocs/wiki/Account-update)                  |

### Products API
| Method   | Description |
|----------|:------------|
| POST     | [Create a new product.](https://github.com/SpontApp/SPONTApiDocs/wiki/Product-create)                       |
| DELETE   | [Remove an existing product.](https://github.com/SpontApp/SPONTApiDocs/wiki/Product-delete)                 |
| GET      | [List existing products.](https://github.com/SpontApp/SPONTApiDocs/wiki/Product-get)                        |
| GET (id) | [Get information about an existing product.](https://github.com/SpontApp/SPONTApiDocs/wiki/Product-details) |
| PUT      | [Update an existing product](https://github.com/SpontApp/SPONTApiDocs/wiki/Product-update)                  |

### Orders API
| Method   | Description |
|----------|:------------|
| POST     | [Create a new order.](https://github.com/SpontApp/SPONTApiDocs/wiki/Order-create)                       |
| DELETE   | [Remove an existing order.](https://github.com/SpontApp/SPONTApiDocs/wiki/Order-delete)                 |
| GET      | [List existing orders.](https://github.com/SpontApp/SPONTApiDocs/wiki/Order-get)                        |
| GET (id) | [Get information about an existing order.](https://github.com/SpontApp/SPONTApiDocs/wiki/Order-details) |
| PUT      | [Update an existing order](https://github.com/SpontApp/SPONTApiDocs/wiki/Order-update)                  |

### OrderItem API
| Method   | Description |
|----------|:------------|
| POST     | [Create a new orderitem.](https://github.com/SpontApp/SPONTApiDocs/wiki/OrderItem-create)                       |
| DELETE   | [Remove an existing orderitem.](https://github.com/SpontApp/SPONTApiDocs/wiki/OrderItem-delete)                 |
| GET      | [List existing orderitems.](https://github.com/SpontApp/SPONTApiDocs/wiki/OrderItem-list)                       |
| GET (id) | [Get information about an existing orderitem.](https://github.com/SpontApp/SPONTApiDocs/wiki/OrderItem-details) |
| PUT      | [Update an existing orderitem](https://github.com/SpontApp/SPONTApiDocs/wiki/OrderItem-update)                  |