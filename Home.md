Welcome to the Rest-Api-By-Arunkumar wiki!
#+BEGIN_QUOTE
```
{
     "bays":[
         {
             "id":1,
             "state":"available",
             "kind":"standard"
         },{
             "id":2,
             "state":"service",
             "kind":"jumbo"
         }
     ]
}
```
#+END_QUOTE

#+BEGIN_EXAMPLE
```
{
    "bays":[
        {
            "id":1,
            "state":"available",
            "kind":"standard"
        },{
            "id":2,
            "state":"service",
            "kind":"jumbo"
        }
    ]
}
```
#+END_EXAMPLE

## Available Course Resources

* [List Courses](https://github.com/Kloudnation/ft-api/wiki/Course-Resources#list-courses)
* [Get Course](https://github.com/Kloudnation/ft-api/wiki/Course-Resources#get-course)

***


## List Courses
Returns a list of available Courses

| URI: | /courses.json |
|:---|:---|
| Method: | GET |
| Authentication: | [Required](https://github.com/Kloudnation/ft-api/wiki/Authentication) |

###### Response Example
```
{
    "courses":[
        {
            "id":813,
            "name":"A. C. Read",
            "address":"NAS Pensacola Bldg 3495",
            "address_additional":"",
            "city":"Pensacola",
            "state":"FL",
            "zip":"32508"
        },{
            "id":814,
            "name":"Abacoa Golf Club",
            "address":"105 Barbados Drive",
            "address_additional":"",
            "city":"Jupiter",
            "state":"FL",
            "zip":"33458"
        },
        ....
        {
            "id":1142,
            "name":"eQuinelle Golf Club",
            "address":"140 Equinelle Drive ",
            "address_additional":"",
            "city":"Kemptville",
            "state":"on",
            "zip":""
        }
    ]
}
```

## Get Course
Returns a single Course object by id

| URI: | /courses/[id].json |
|:---|:---|
| Method: | GET |
| Authentication: | [Required](https://github.com/Kloudnation/ft-api/wiki/Authentication) |

###### Response Example
```
{
    "course":{
        "id":800,
        "name":"Strawberry Farms Golf Club",
        "address":"11 Strawberry Farms Rd",
        "address_additional":"",
        "city":"Irvine",
        "state":"CA",
        "zip":"92612"
    }
}
```

