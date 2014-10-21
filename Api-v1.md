# /api/v1
The first version of our Lime API.
## Vertices
These are operations which modify the Vertices.
### Retrieving the Body Vertex
DEFINITION:
```
GET http://www.portphilio.com:5001/api/v1/body/
```
EXAMPLE REQUEST:
```
GET http://www.portphilio.com:5001/api/v1/body/
```
EXAMPLE RESPONSE:
```
{
    "result": {
        "title": "",
        "predset": [],
        "succset": [
            {
                "title": "INSTALLATIONS",
                "owner": "537e6399e5884fc7038e0831",
                "succset": [
                    "5395c702e5884f179ebef953"
                ],
                "_cls": "Vertex.Category",
                "predset": [],
                "_id": "5395c701e5884f179ebef94c",
                "slug": "installations"
            },
            {
                "title": "SCULPTURE",
                "owner": "537e6399e5884fc7038e0831",
                "succset": [],
                "_cls": "Vertex.Category",
                "predset": [],
                "_id": "5395c702e5884f179ebef94f",
                "slug": "sculpture"
            }
        ],
        "_cls": "Vertex.Body",
        "owner": "537e6399e5884fc7038e0831",
        "_id": "5395c701e5884f179ebef94a",
        "slug": "",
        "source": true
    }
}
```
***
### Setting the Body's succset:
DEFINITION:
```
POST http://www.portphilio.com:5001/api/v1/body/succset/
```
EXAMPLE REQUEST:
```
{
    "succset": [
        "5395c701e5884f179ebef94c",
        "5395c702e5884f179ebef94f"
    ]
}
```
EXAMPLE RESPONSE:
```
{
    "result": "success"
}
```
***
### Getting the list of vertices of a certain type
DEFINITION:
```
GET http://www.portphilio.com:5001/api/v1/{type}/
```
EXAMPLE REQUEST:
```
GET http://www.portphilio.com:5001/api/v1/category/
```
EXAMPLE RESPONSE:
``` 
{
  "result": [
    {
      "title": "INSTALLATIONS", 
      "predset": [], 
      "succset": [
        "5395c702e5884f179ebef953"
      ], 
      "_cls": "Vertex.Category", 
      "owner": "537e6399e5884fc7038e0831", 
      "_id": "5395c701e5884f179ebef94c", 
      "slug": "installations"
    }, 
    {
      "title": "SCULPTURE", 
      "predset": [], 
      "succset": [], 
      "_cls": "Vertex.Category", 
      "owner": "537e6399e5884fc7038e0831", 
      "_id": "5395c702e5884f179ebef94f", 
      "slug": "sculpture"
    }
  ]
}
```
***
### Get a specific vertex (any type of vertex)
DEFINITION:
```
GET http://www.portphilio.com:5001/api/v1/{type}/{id}
```
EXAMPLE REQUEST:
```
GET http://www.portphilio.com:5001/api/v1/category/5395c701e5884f179ebef94c
```
EXAMPLE RESPONSE:
```
{
  "result": {
    "title": "INSTALLATIONS", 
    "predset": [], 
    "succset": [
      {
        "medium": "Archival Ink Jet Print on Canvas", 
        "date": "2010", 
        "description": "Range is a manipulated photograph taken of a military proving ground in Nevada. The resolution of the photograph was deliberately modified multiple times and layered together in a composite image. The resulting photograph appears to have multiple resolutions determined by the viewing distance.\nCollaboration between Maggie Casey and Jeffrey Stockbridge.", 
        "title": "Range", 
        "owner": "537e6399e5884fc7038e0831", 
        "succset": [
          "5395c704e5884f179ebef956", 
          "5395c705e5884f179ebef959", 
          "5395c706e5884f179ebef95c"
        ], 
        "_cls": "Vertex.Work", 
        "predset": [], 
        "_id": "5395c702e5884f179ebef953", 
        "slug": "range", 
        "size": "13' x 4'"
      }
    ], 
    "_cls": "Vertex.Category", 
    "owner": "537e6399e5884fc7038e0831", 
    "_id": "5395c701e5884f179ebef94c", 
    "slug": "installations"
  }
}
```
***
### Setting a Vertex's succset (any type of Vertex)
DEFINITION:
```
POST http://www.portphilio.com:5001/api/v1/{type}/{id}/succset/
```
EXAMPLE REQUEST:
```
POST http://www.portphilio.com:5001/api/v1/work/5395c702e5884f179ebef953/succset/
{
    "succset": [
        "5395c704e5884f179ebef956",
        "5395c705e5884f179ebef959",
        "5395c706e5884f179ebef95c"
    ]
}
```
EXAMPLE RESPONSE:
```
{
    "result": "success"
}
```
***
# Proposed endpoints
These endpoints are not yet implemented.

### Get a list of tags
**`/tag/`**
```
[
  {
    "_cls": "Vertex.Tag",
    "_id": "abcdef124567890"
    "slug": "tag-1", 
    "title": "Tag 1"
  },
  {
    "_cls": "Vertex.Tag",
    "_id": "abcdef124567890"
    "slug": "tag-2", 
    "title": "Tag 2"
  }
]
```
***
### Get a specific tag
**`/tag/{id}`**
```
{
  "_id": "537226abcdef12456789004c3",
  "_cls": "tag",
  "title": "Tag-1", 
  "slug": "tag-1", 
  "predset": [],
  "succset": [
    {
      "_cls": "Vertex.Work",
      "_id": "abcdef124567890"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "_cls": "category",
      "_id": "abcdef124567890"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "_cls": "tag",
      "_id": "abcdef124567890"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}
```
***
### Put a new group of things into a tag
**`PUT /tag/{id}/succset`**
***
### Events
**`/event/`**
```
{that: true}
```
**`/event/{id}`**
```
{that: true}
```