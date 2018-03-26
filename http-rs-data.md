# Client HTTP API

## Collections of Resources
**URL template**: `/{collectionName}`

### List (query)
#### Request
**Method**: GET
**Headers**  
- `Accept: application-json`  

**Query String Parameters**
- $expand (optional): if provided, the response payload will include also this entity's associations if any.
- $select (optional): if provided, will list only the specified entity properties. Accepts multiple values delimited with comma (,)

**Body**: DAO ORM specification (json formatted)  

#### Response

**Response codes**
- `200 OK`

**Headers**
- `X-dservice-list-count`: supplies the number of entities returned by this query. This convenience value can be used get the entities payload and total count in a single call. Note that this is the total count of entities without any filters applied.

**Response Body**
A JSON encoded array of entities.

### Create

#### Request
**Method**: POST
**Headers**  
- `Content-type: application-json`  
- `Accept: application-json`  

**Query String Parameters**
- $cascaded (optional): if associated objects are provided inline as part of the request payload, they will be created too.

**Body**: DAO ORM specification (json formatted)  

#### Response

**Response codes**
- `204 No Content` (if a single resource creation has been requested)

**Headers**
- `Location`: (optional) absolute URL of the created resource in this collection **IF** the create request was for a **SINGLE** resource. The header is not set otherwise and instead the ids of the created resource are returned as array in the response body.

**Response Body**
If a single resource creation was request the response has no body (and HTTP code is 204 NO CONTENT). If multiple resource creation has been requested, the response body is JSON encoded Array of the created resources identifiers.

#### Count
**Method**: GET
**Headers**  
- `Accept: application-json`  

#### Response

**Response codes**
- `200 OK`

**Response Body**: JSON object with a single property `count` and an integer value for the total number of entities in this collection

## Resources
### URL template
`/{collectionName}/{resourceId}`

### Update
**Method**: PUT
**Headers**  
- `Content-type: */json`  
- `Accept: application-json`  

**Query String Parameters**
- $cascaded (optional): if associated objects are provided inline as part of the request payload, they will be created too.

**Body**: DAO ORM specification (json formatted) with ID of updated resource included (must match the resourceId) in the URL path

#### Response

**Response codes**
- `204 No Content`

### Delete
**Method**: DELETE
#### Response

**Response codes**
- `204 No Content` (if a single resource creation has been requested)

### Get

#### Request
**Method**: GET
**Headers**  
- `Accept: application-json`  

**Query String Parameters**
- $expand (optional): if provided, the response payload will include also this entity's associations if any.
- $select (optional): if provided, will list only the specified entity properties. Accepts multiple values delimited with comma (,)

**Body**: DAO ORM specification (json formatted)  

#### Response

**Response codes**
- `204 No Content` (if a single resource creation has been requested)

**Headers**
- `Location`: (optional) absolute URL of the created resource in this collection **IF** the create request was for a **SINGLE** resource. The header is not set otherwise and instead the ids of the created resource are returned as array in the response body.

**Response Body**
If a single resource creation was request the response has no body (and HTTP code is 204 NO CONTENT). If multiple resource creation has been requested, the response body is JSON encoded Array of the created resources identifiers.

## Associations
**URL template**: `/{collectionName}/{resourceId}/{associationName}`

#### List Associations

#### Request
**Method**: GET
**Headers**  
- `Accept: application-json`  

#### Response

**Response codes**
- `200 OK`

**Response Body**
JSON formatted array of associated entities or an object depending on the association multiplicity definition

#### Create Association

TODO


## Collection Definition
**URL template**: `/{collectionName}/metadata`

### Get

#### Request

**Method**: GET
**Headers**  
- `Accept: application-json`  

#### Response

**Response codes**
- `200 OK`

**Response Body**
DAO ROM definition for the entities of this collection type
