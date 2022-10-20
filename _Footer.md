# Using for Restaurant’smodule.
**this path goes under /restaurant/*****
### Like and search restaurant
add data about restaurant from google map’s api
#### URL
`POST /res`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|res_id|String|latitude|
|user_|String|latitude|
|longtitude|String|longtitude|
|radius|int|radius|
EXAMPLE
```
{
name: "COMPUTER"
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|res_id|String|restaurant id|
|res_name| string |name of the restaurant|
EXAMPLE
```
{
type : "Computer"
}
```
#### fail
`400 ` ( Create restaurant failed )
***
