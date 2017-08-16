# Create Account

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/

**Method** - POST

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
The POST method is used to create an account.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/

### Request:
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"name": "Account1",
	"email": "account1@demo.com",
	"street": "Weesperstraat",
	"street_number": "61-105",
	"city": "Amsterdam",
	"state": "Noord-Holland",
	"country": "The Netherlands"
	"postcode": "1018VN",
	"custom_value": "1250"
}
```

### Response:
```
{
   "errors" : [],
   "success" : 1,
   "result" : {
      "street" : "Weesperstraat",
      "balance" : 0,
      "name" : "Account1",
      "country" : "The Netherlands",
      "discount" : 0,
      "postalcode" : "1018VN",
      "state" : "Noord-Holland",
      "type" : "",
      "city" : "Amsterdam",
      "active" : 1,
      "custom_value" : "1250",
      "street_number" : "61-105",
      "id" : "1",
      "has_discount" : 0,
      "email" : "account1@demo.com",
      "image" : ""
   }
}

```

## Errors

For example, if the name of an account is not specified, an error will be shown:

### Request:
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"name": ""
}
```

### Response:
```
{
  "success": 0,
  "result": "",
  "errors": [
		"Name is required"
	]
}
```

## Error Messages

The possible errors for this API calls are listed below.

|	Error   							   |	Explanation																									           	|
|:---------------------	   |:-------------------------------------------------------------------------|
| Name is required         | Name needs to be specified.                                              |
| Name already exists      | The name needs to be unique.                                             |
| Invalid email	           | The user needs to enter a valid email, e.g.: account@demo.com.           |
|	Email is required        | Email address needs to be specified.	                                    |
|	Email already exists	   | The email address needs to be unique.	                                  |
|	Invalid phone number	   | The phone number can have a maximum of 11 characters, e.g.: +31123456789.|
| Phone number is required | Phone number needs to be specified.                                      |
|	Invalid API KEY	         | The generated API key and API key need to match.                         |
