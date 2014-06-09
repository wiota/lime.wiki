# api v1
/api/v1

## Vertices

**`/body/`**
```
{
  "owner": "abcdef124567890",
  "_cls": "Vertex.Portfolio",
  "_id": "abcdef124567890"
  "succset": [
    {
      "_cls": "Vertex.Work",
      "_id": "abcdef124567890"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "_cls": "Vertex.Category",
      "_id": "abcdef124567890"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "_cls": "Vertex.Tag",
      "_id": "abcdef124567890"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}

```

------------------------------------------------

**`/body/{id}`**
```
{
  "_id": "abcdef124567890", 
  "_cls": "Vertex.Category",
  "title": "Sculpture", 
  "slug": "sculpture", 
  "predset": [],
  "succset": [
    {
      "_cls": "Vertex.Work",
      "_id": "abcdef124567890"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "_cls": "Vertex.Category",
      "_id": "abcdef124567890"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "_cls": "Vertex.Tag",
      "_id": "abcdef124567890"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}
```

**`PUT /category/{id}/succset`**

------------------------------------------------

**`/category/`**
```
[
  {
    "_cls": "Vertex.Category",
    "_id": "abcdef124567890"
    "slug": "category-1", 
    "title": "Category 1"
  },
  {
    "_cls": "Vertex.Category",
    "_id": "abcdef124567890"
    "slug": "category-2", 
    "title": "Category 2"
  }
]
```

------------------------------------------------

**`/category/{id}`**
```
{
  "_id": "abcdef124567890", 
  "_cls": "Vertex.Category",
  "title": "Sculpture", 
  "slug": "sculpture", 
  "predset": [],
  "succset": [
    {
      "_cls": "Vertex.Work",
      "_id": "abcdef124567890"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "_cls": "Vertex.Category",
      "_id": "abcdef124567890"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "_cls": "Vertex.Tag",
      "_id": "abcdef124567890"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}
```

**`PUT /category/{id}/succset`**

------------------------------------------------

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

------------------------------------------------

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
**`PUT /tag/{id}/succset`**

------------------------------------------------

**`/work/{id}`**
```
{
  "_id": "537226abcdef12456789004c3", 
  "_cls": "Vertex.Work",
  "title": "Work 1", 
  "slug": "work-1", 
  "predset": [],
  "succset": [
    {
      "_cls": "Vertex.Medium.Photo",
      "_id": "abcdef124567890"
      "url": "s3.amazon.com/fdasdfdw", 
      "caption": "Photo 1"
    }, 
    {
      "_cls": "Vertex.Medium.Video",
      "_id": "abcdef124567890",
      "url": "vimeo.com/ffadfasf", 
      "caption": "Video 1"
    }
  ]
}
```

**`PUT /work/{id}/succset`**

**`/event/`**
```
{that: true}
```
**`/event/{id}`**
```
{that: true}
```
