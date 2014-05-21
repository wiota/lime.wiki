# api v1
/api/v1

## subsets

**`/category/`**
```
[
  {
    "archtype": "category",
    "_id": "708b4f7325f200"
    "slug": "category-1", 
    "title": "Category 1"
  },
  {
    "archtype": "category",
    "_id": "708b4f7325f200"
    "slug": "category-2", 
    "title": "Category 2"
  }
]
```

------------------------------------------------

**`/category/{slug}`**
**`/category/{id}`**
```
{
  "_id": "537226708b4f7325f20004c3", 
  "archtype": "category",
  "title": "Sculpture", 
  "slug": "sculpture", 
  "subset": [
    {
      "archtype": "work",
      "_id": "708b4f7325f200"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "archtype": "category",
      "_id": "708b4f7325f200"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "archtype": "tag",
      "_id": "708b4f7325f200"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}
```

------------------------------------------------

**`/tag/`**
```
[
  {
    "archtype": "tag",
    "_id": "708b4f7325f200"
    "slug": "tag-1", 
    "title": "Tag 1"
  },
  {
    "archtype": "tag",
    "_id": "708b4f7325f200"
    "slug": "tag-2", 
    "title": "Tag 2"
  }
]
```

------------------------------------------------

**`/tag/{slug}`**
**`/tag/{id}`**
```
{
  "_id": "537226708b4f7325f20004c3",
  "archtype": "tag",
  "title": "Metallurgy", 
  "slug": "metallurgy", 
  "subset": [
    {
      "archtype": "work",
      "_id": "708b4f7325f200"
      "slug": "work-title-1", 
      "title": "Work Title 1"
    }, 
    {
      "archtype": "category",
      "_id": "708b4f7325f200"
      "slug": "category-1", 
      "title": "Category 1"
    },
    {
      "archtype": "tag",
      "_id": "708b4f7325f200"
      "slug": "tag-1", 
      "title": "Tag 1"
    }
  ]
}
```
------------------------------------------------

**`/work/{id}`**
**`/work/{slug}`**
```
{
  "_id": "537226708b4f7325f20004c3", 
  "archtype": "work",
  "title": "Work 1", 
  "slug": "work-1", 
  "media": [
    {
      "archtype": "photo",
      "_id": "708b4f7325f200"
      "url": "s3.amazon.com/fdasdfdw", 
      "caption": "Photo 1"
    }, 
    {
      "archtype": "video",
      "_id": "708b4f7325f200",
      "url": "vimeo.com/ffadfasf", 
      "caption": "Video 1"
    }
  ]
}
```

**`/event/`**
**`/event/{id}`**
```
{that: true}
```

## media

**/photo/{id}**
```
{
  "_id": "b4f7325f20537226708004c3", 
  "archtype": "photo",
  "href": "http://s3.amazonaws.com/ajdkfjdriouewu",
  "title": "Photo 1"
}
```

------------------------------------------------

**`/video/{id}`**
```
{
  "_id": "b4f7325f20537226708004c3",
  "archtype": "video",
  "href": "http://vimeo.com/138463",
  "title": "Video 1",

}
```