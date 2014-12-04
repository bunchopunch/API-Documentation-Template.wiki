| Method        | URI            | Description   |
| ------------- | -------------- | ------------- |
| GET           | /items         | Get the collection of item objects |
| GET           | /items/{id}    | Get the details of an item object |
| GET           | /items/search  | Search by item name |

## [GET] /items/

**Example:** `/items`

**Command:** Example-CQRS-Command (If used)

**Successful Response:**

**Code**: 200

**Header:** `Location=/Some/location`

    {
      "json": "object"
    }
####Error Response:

**Code**: 500

**Header:** `Location=/Some/location/{NewItemId}`

**Body:**

    {
      "json": "object"
    }

**Description:**
Full Description Lorem ipsum dolor sit amet.

**Parameters:**

| Name        | Description   |
| ------------- | -------------- |
| ParameterName | Lorem ipsum dolor sit amet. |
===