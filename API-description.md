# Overview

The following API endpoints can be used to programmatically manage groups and shopping lists.

For details, please see the individual endpoint information within the [API reference](#api-reference) section.

# API reference

## Get shopping list contents

Returns a collection of items with quantities.

#### Resource URL

https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

| Name | Required | Description | Default value | Example |
|:----:|:--------:|:------------|---------------|:---------:|
| offset | optional | The starting index of the queried items. | | 100 |
| pageSize | optional | The number of items to return. | | 20 |

### Example Request

```
GET https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries?offset=0&pageSize=20
```

### Example Response

```
{
  "offset": 0,
  "totalItemCount": 1,
  "items": [
    {
      "id": 1,
      "name": "milk",
      "quantity": "1 l"
    }
  ]
}
```

## Add item to shopping list

Inserts a new item with its quantity into the shopping list.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/shopping-list-entries

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
POST https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries
{
  "name": "milk",
  "quantity": "1 l"
}
```

### Example Response

```
{
  "id": 7,
  "name": "milk",
  "quantity": "1 l"
}
```

## Update item in shopping list

Updates an item with its quantity.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/shopping-list-entries/{shoppingListEntryId}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
PUT https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries/7
{
  "name": "bread",
  "quantity": "0.5 kg"
}
```

### Example Response

```
{
  "id": 7,
  "name": "bread",
  "quantity": "0.5 kg"
}
```

## Remove item from shopping list

Removes an item.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/shopping-list-entries/{shoppingListEntryId}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
DELETE https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries/7
```

### Example Response

*No response body*

## Get invite codes

Returns a collection of invite codes belonging to the group. Only the group owner has access to this endpoint.<br/>
At the moment one invite code per group is allowed.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/invite-codes

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
GET https://shoppy.freeddns.org/api/Groups/19/invite-codes
```

### Example Response

```
{
  "value": "ABC123"
}
```

## Regenerate invite code

Generates a new invite code that replaces the old one. Only the group owner has access to this endpoint.<br/>
At the moment one invite code per group is allowed.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/invite-codes

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
POST https://shoppy.freeddns.org/api/Groups/19/invite-codes
```

### Example Response

```
{
  "value": "QWE456"
}
```

## Join group with invite code

Join an existing group as a member.

### Resource URL

https://shoppy.freeddns.org/api/Groups/join/{inviteCode}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Example Request

```
POST https://shoppy.freeddns.org/api/Groups/join/QWE456
```

### Example Response

*No response body*