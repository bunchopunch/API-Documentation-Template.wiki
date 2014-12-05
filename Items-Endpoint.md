## [GET] /items/

**Example:** `/items`

**Command:** Example-CQRS-Command (If used)

**Description:**
Full Description Lorem ipsum dolor sit amet.

**Parameters:**

| Name        | Description   |
| ------------- | -------------- |
| ParameterName | *Optional* - Lorem ipsum dolor sit amet. |

####Successful Response:

**Code**: 200

**Header:** `Location=/Some/location`

**Body:**
````
{
  "json": "object"
}
````
####Error Response:

**Code**: 500

**Header:** `Location=/Some/location/{NewItemId}`

**Body:**
````
{
  "json": "object"
}
````
===

## [POST] /items/

**Example:** `/items`

**Command:** Example-CQRS-Command (If used)

**Description:**
Full Description Lorem ipsum dolor sit amet.

**Parameters:**

| Name        | Description   |
| ------------- | -------------- |
| ParameterName | Lorem ipsum dolor sit amet. |

####Successful Response:

**Code**: 200

**Header:** `Location=/Some/location`

**Body:**
````
{
  "json": "object"
}
````
####Error Response:

**Code**: 500

**Header:** `Location=/Some/location/{NewItemId}`

**Body:**
````
{
  "json": "object"
}
````
===