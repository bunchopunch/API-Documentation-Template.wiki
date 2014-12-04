## [GET] /items/{id}

**Example:** `/items/19564`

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