# Using for restaurant’s module.
**this path goes under /restaurant /*****
### Like and search restuarant
add data about restaurant from google map’s api
#### URL
`POST /res`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| like| Boolean| like or not|

EXAMPLE
```
{
res_id : “ChIJi6C1MxquEmsR9-c-3O48ykI”,
user_id: “12asfsef324123”,
like: “true”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|

EXAMPLE
```
{
res_id : “ChIJi6C1MxquEmsR9-c-3O48ykI”,
user_id: “12asfsef324123”
}
```
#### fail
`400 ` ( Create restaurant failed )
***
