# Eurocore 

**Eurocore** is a web API (Application Programming Interface) designed to manage shared resources on the browser game [NationStates](https://www.nationstates.net). The API currently has endpoints for managing dispatches and sending telegrams, but will be extended to allow for posting on a region's Regional Message Board (RMB), as well as monitoring of a region's World Assembly (WA) population. 

A colon before a segment of an endpoint indicates that that segment is a variable. An asterisk next to an endpoint indicates that that endpoint requires authentication. Examples of the request body and return type will be shown where applicable.

## Dispatches
### GET /dispatch/:id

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

### GET /dispatches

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

### GET /dispatches/:nation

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
    "nation": "dispatch_posting_nation"
  }
]
```
### \* POST /dispatch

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

### \* PUT \dispatch\:id

Request Body:
```
{
  "title": "New Dispatch Title",
  "text": "This dispatch text ha been modified.",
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

### \* DELETE \dispatch\:id

Deletes an existing dispatch.

Returns:
```
{
  "id": 8675309,
  "nation": "dispatch_posting_nation"
}
```

## Telegrams
- To be written.

## User Management
- To be written.