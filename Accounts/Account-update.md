# Update Account

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/**<id>**

**Method** - PUT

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
PUT method with id is used to update the details of the specified account.   
Only the attributes that require an update can be passed as an request.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/**<id>**

### Request:
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"name": "Account_new",
	"email": "account_new@demo.com"
}
```

### Response:
```
{
   "success" : 1,
   "errors" : [],
   "result" : {
      "balance" : "0",
      "postalcode" : "1018VN",
      "city" : "Amsterdam",
      "email" : "account_new@demo.com",
      "country" : "The Netherlands",
      "type" : "",
      "state" : "Noord-Holland",
      "name" : "Account_new",
      "street_number" : "61-105",
      "active" : "1",
      "id" : "1",
      "has_discount" : "0",
      "image" : "",
      "custom_value" : "1250",
      "street" : "Weesperstraat",
      "discount" : "0.00"
   }
}
```

## Errors
For example, if an existing email is entered and phone number is invalid,
an error will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
  "email": "account1@demo.com",
  "phone": "+31624"
}
```

### Response:
```
{
   "success" : 0,
   "errors" : [
      "Email already exists",
      "Invalid phone number"
   ],
   "result" : ""
}
```

## Error Messages
The possible errors for this API call are listed below.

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
