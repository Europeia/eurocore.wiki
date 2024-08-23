Welcome to the eurocore documentation!

A colon before a segment of an endpoint indicates that that segment is a variable. An asterisk next to an endpoint indicates that that endpoint requires authentication. Examples of the request body and return type will be shown where applicable.

# Dispatches
## GET /dispatch/:id

Returns information about a specific managed dispatch. 

Returns:
```
{
  "id": 8675309,
  "nation": "dispatch_posting_nation",
  "category": 8,
  "subcategory": 845,
  "title": "Dispatch title",
  "text": "This is the dispatch text.",
  "created_by": "upc"
}
```

## GET /dispatches

Returns header information about all active managed dispatches.

Returns:
```
[
  {
    "id": 8675309,
    "nation": "dispatch_posting_nation"
  },
  {
    "id": 8675310,
    "nation": "a_different_nation"
  }
]
```

## GET /dispatches/:nation

Returns header information about all active managed dispatches from a specified nation.

Returns:
```
[
  {
    "id": 8675309,
    "nation": "dispatch_posting_nation"
  },
  {
    "id": 8675310,
    "nation": "dispatch_posting_nation"
  }
]
```
## POST /dispatch \*

Request Body:
```
{
  "nation": "dispatch_posting_nation",
  "title": "New Dispatch",
  "text": "This is a brand new dispatch.",
  "category": 8,
  "subcategory": 845
}
```

Creates a new dispatch.

Returns:
```
{
  "id": 8675309,
  "nation": "dispatch_posting_nation"
}
```

## PUT /dispatch/:id \*

Request Body:
```
{
  "title": "New Dispatch Title",
  "text": "This dispatch text has been modified.",
  "category": 3,
  "subcategory": 315
}
```

Modifies an existing dispatch.

Returns:
```
{
  "id": 8675309,
  "nation": "dispatch_posting_nation"
}
```

## DELETE /dispatch/:id \*

Deletes an existing dispatch.

Returns:
```
{
  "id": 8675309,
  "nation": "dispatch_posting_nation"
}
```

# Telegrams
- To be written.

# User Management
- To be written.