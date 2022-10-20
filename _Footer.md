# Using for resta's module.
**this path goes under /book/*****
### Like and search restaurant
add data about restaurant from google map’s api
#### URL
`POST /type`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| name | string | name of book's type |
EXAMPLE
```
{
name: "COMPUTER"
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| type | string | book's type |
EXAMPLE
```
{
type : "Computer"
}
```
#### fail
`500 ` ( Create type failed )
***
