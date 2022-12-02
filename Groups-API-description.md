# Overview

The following API endpoints can be used to programmatically manage groups and shopping lists.

For details, please see the individual endpoint information within the [API reference](#api-reference) section.

# API reference

## Get shopping list contents

Returns a collection of items with quantities.

### Resource URL

https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                              | Default value | Example |
| :------: | :------: | :--------------------------------------- | ------------- | :-----: |
|  offset  | optional | The starting index of the queried items. |               |   100   |
| pageSize | optional | The number of items to return.           |               |   20    |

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

### Parameters

|  Name   | Required | Description              | Default value | Example |
| :-----: | :------: | :----------------------- | ------------- | :-----: |
| groupId | required | Identifier of the group. |               |   11    |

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

### Parameters

|        Name         | Required | Description              | Default value | Example |
| :-----------------: | :------: | :----------------------- | ------------- | :-----: |
|       groupId       | required | Identifier of the group. |               |   11    |
| shoppingListEntryId | required | Identifier of the item.  |               |    3    |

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

### Parameters

|        Name         | Required | Description              | Default value | Example |
| :-----------------: | :------: | :----------------------- | ------------- | :-----: |
|       groupId       | required | Identifier of the group. |               |   11    |
| shoppingListEntryId | required | Identifier of the item.  |               |    3    |

### Example Request

```
DELETE https://shoppy.freeddns.org/api/Groups/19/shopping-list-entries/7
```

### Example Response

_No response body_

## Get invite codes

Returns a collection of invite codes belonging to the group. Only the group owner has access to this endpoint.<br/>
At the moment one invite code per group is allowed.

### Resource URL

https://shoppy.freeddns.org/api/Groups/{groupId}/invite-codes

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|  Name   | Required | Description              | Default value | Example |
| :-----: | :------: | :----------------------- | ------------- | :-----: |
| groupId | required | Identifier of the group. |               |   11    |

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

### Parameters

|  Name   | Required | Description              | Default value | Example |
| :-----: | :------: | :----------------------- | ------------- | :-----: |
| groupId | required | Identifier of the group. |               |   11    |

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

_No response body_

## Create new group

Create a new group and become its owner.

### Resource URL

https://shoppy.freeddns.org/api/Users/{username}/groups

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                                              | Default value | Example |
| :------: | :------: | :------------------------------------------------------- | ------------- | :-----: |
| username | required | Name of the user who will become the owner of the group. |               |   tim   |

### Example Request

```
POST https://shoppy.freeddns.org/api/Users/alice/groups
{
  "name": "Friends"
}
```

### Example Response

```
{
  "id": 20,
  "name": "Friends",
  "memberCount": 1
}
```

## Get groups of user

Get groups of the specified user.

### Resource URL

https://shoppy.freeddns.org/api/Users/{username}/groups

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                                     | Default value | Example |
| :------: | :------: | :---------------------------------------------- | ------------- | :-----: |
| username | required | Name of the user whose groups we want to query. |               |   tim   |
|  offset  | optional | The starting index of the queried items.        |               |   100   |
| pageSize | optional | The number of items to return.                  |               |   20    |

### Example Request

```
GET https://shoppy.freeddns.org/api/Users/alice/groups?offset=0&pageSize=10
```

### Example Response

```
{
  "offset": 0,
  "totalItemCount": 1,
  "items": [
    {
      "id": 20,
      "name": "Friends",
      "memberCount": 1
    }
  ]
}
```

## Get details about group

Get details about the specified group.

### Resource URL

https://shoppy.freeddns.org/api/Users/{username}/groups/{groupId}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                                | Default value | Example |
| :------: | :------: | :----------------------------------------- | ------------- | :-----: |
| username | required | Name of the user who belongs to the group. |               |   tim   |
| groupId  | required | Identifier of the group.                   |               |   11    |

### Example Request

```
GET https://shoppy.freeddns.org/api/Users/alice/groups/20
```

### Example Response

```
{
  "id": 20,
  "name": "Friends",
  "members": [
    "Alice",
    "Bob"
  ],
  "isOwnedByUser": true
}
```

## Update group

Updates the group.

### Resource URL

https://shoppy.freeddns.org/api/Users/{username}/groups/{groupId}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                                     | Default value | Example |
| :------: | :------: | :---------------------------------------------- | ------------- | :-----: |
| username | required | Name of the user who is the owner of the group. |               |   tim   |
| groupId  | required | Identifier of the group.                        |               |   11    |

### Example Request

```
PUT https://shoppy.freeddns.org/api/Users/alice/groups/20
{
  "name": "Family"
}
```

### Example Response

```
{
  "id": 20,
  "name": "Family",
  "memberCount": 4
}
```

## Delete group

Deletes the group.

### Resource URL

https://shoppy.freeddns.org/api/Users/{username}/groups/{groupId}

### Resource Information

Response formats: JSON<br/>
Requires authentication?: Yes

### Parameters

|   Name   | Required | Description                                     | Default value | Example |
| :------: | :------: | :---------------------------------------------- | ------------- | :-----: |
| username | required | Name of the user who is the owner of the group. |               |   tim   |
| groupId  | required | Identifier of the group.                        |               |   11    |

### Example Request

```
DELETE https://shoppy.freeddns.org/api/Users/alice/groups/20
```

### Example Response

_No response body_
