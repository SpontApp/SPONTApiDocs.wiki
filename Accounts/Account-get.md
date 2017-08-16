# Get Account List

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/

**Method** - GET

## Parameters

| Attributes        | Type         	 | Value 					  |	Description			| Required		     |
| ------------------|:--------------:|-----------------:|----------------:|-----------------:|
| id		            | id      			 | 1                | Account id      |	Optional		     |
| name              | string       	 | Account1         | Name	          |	Yes	             |
| email			        | string         | account1@demo.com| Email address   |	Optional - unique|
| street		        | string         | Weesperstraat    | Street	address	|	Optional		     |
| street_number     | string/number  | 61-105			      | Street number		|	Optional		     |
| city              | string		     | Amsterdam        | City		        |	Optional		     |
| state             | string		     | Noord-Holland    | State		        |	Optional		     |
| country           | string		     | The Netherlands  | Country 		    |	Optional		     |
| postalcode        | string/number  | 1018VN		        | Postal code	    |	Optional	       |
| custom_value			| string         | 1250			        | Custom value    |	Optional	       |

## Description
GET method without id returns the details of all the accounts.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/    

## Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```

## Response
```
{
  "errors" : [],
     "success" : 1,
     "result" : {
        "pageNo" : 1,
        "data" : [
           {
             "country" : "The Netherlands",
             "state" : "Noord-Holland",
             "street_number" : "61-105",
             "postalcode" : "1018VN",
             "custom_value" : "1250",
             "id" : "1",
             "discount" : "0.00",
             "image" : "",
             "email" : "account1@demo.com",
             "name" : "Account1",
             "street" : "Weesperstraat",
             "active" : "1",
             "has_discount" : "0",
             "city" : "Amsterdam",
             "balance" : "0",
             "type" : ""
          },
          {
            "country" : "The Netherlands",
            "state" : "Noord-Holland",
            "street_number" : "61-105",
            "postalcode" : "1018VN",
            "custom_value" : "1250",
            "id" : "2",
            "discount" : "0.00",
            "image" : "",
            "email" : "account2@demo.com",
            "name" : "Account2",
            "street" : "Weesperstraat",
            "active" : "1",
            "has_discount" : "0",
            "city" : "Amsterdam",
            "balance" : "0",
            "type" : ""
          },
          {
            "country" : "The Netherlands",
            "state" : "Noord-Holland",
            "street_number" : "61-105",
            "postalcode" : "1018VN",
            "custom_value" : "1250",
            "id" : "3",
            "discount" : "0.00",
            "image" : "",
            "email" : "account3@demo.com",
            "name" : "Account3",
            "street" : "Weesperstraat",
            "active" : "1",
            "has_discount" : "0",
            "city" : "Amsterdam",
            "balance" : "0",
            "type" : ""
          }
        ],
        "limit" : 0,
        "total" : 3,
        "totalPages" : 1
    }
}
```

## Errors
If the API key is invalid, an error will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8e
}
```

### Response:
```
{
   "success" : 0,
   "errors" : [
      "Access Denied. Invalid api key"
   ],
   "result" : {}
}
```

## Error Messages
The possible error for this API call is listed below.

|	Error       			|	Explanation			       													     	|
|:------------------|:------------------------------------------------------|
| Invalid API KEY	  | The generated API key and API key need to match.      |
