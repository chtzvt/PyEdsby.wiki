This page compiles the different schemas for data returned by PyEdsby's various methods. 

# Return Schemas
Dicts returned by methods which retrieve data from Edsby.

## ClassList 
```
"<class NID>": {
    "human_name": "<human readable class name>",
    "rid": <class RID>,
    "course_code": <course code>,
    "average": '<optional average if returned from getAllClassAverages>',
    "teacher": {
        "name": "<teacher name>",
        "nid": '<teacher nid>'
}
```

## Raw Class Data - Current
```
"r<class RID>": {
    "nodetype": 3,
    "reltype": 4,
    "parentsAllowed": 3,
    "nid": <class NID>,
    "nodesubtype": 2,
    "teacherNid": <teacher NID>,
    "fraction": "3/8",
    "rid": <class RID>,
    "class": {
        "data": {
            "ShowAverage": "0"
        },
        "details": {
            "info": {
                "code": "<school course code>",
                "teachernid": <teacher NID>,
                "param": "<teacher Name>"
            },
            "course": "<human readable course name>",
            "new": {
                "messages": 0,
                "results": 0
            }
        },
        "ShowAverage": "0"
    },
    "studentLock": 2
},
```

## Raw Class Data - Historical
```
"r<course RID>": {
    "nodetype": 3,
    "Title": "<human readable name>",
    "reltype": 12,
    "value": someValue,
    "nodesubtype": 2,
    "course": {
        "class": {
            "text": {
                "line2": {
                    "code": "<course code>",
                    "name": "<teacher name>"
                },
                "line1": "<human readable name>"
            }
        },
        "basic": {
            "text": {
                "line1": "<course code>"
            }
        }
    },
    "nid": <course NID>,
    "rid": <course RID>
}
```

## Assignment Data
```
"<NID>": {
    "sdate": "<guess: share date(?)>",
    "graded": <1 or 0, whether assignment was graded>,
    "weighting": <maximum possible points for assignment>,
    "rid": <assignment RID>,
    "state": "0", <- dunno what this is for
    "score": <number of points earned on an assignment>,
    "noavg": false, <whether or not the score was averaged?>
    "scheme": "gs_outof",  <maybe if assignments are points possible/max score?>
    "type": "0", <- dunno what this is for
    "columns": "{\"0\":80}",  <- dunno what this is for
    "fraction": "number/1", <- dunno what this is for. number looks like an NID(?)
    "summative": "1", <- dunno what this is for
    "nid": <assignment NID>,
    "cdate": "<guess: created date(?)>",
    "date": "<guess: date grade was entered(?)>",
    "esubmit": <0 or 1, guess: whether assignment was electronically submitted(?)>,
    "nodetype": 6, <- dunno what this is for
    "name": "<human name>",
    "thread": <same as NID>,
    "nodesubtype": 3, <- dunno what this is for
    "scorePercentage": <computed score percentage>,
    "published": "<1 or 0: true or false if assignment was published>"
}
```

# Input Types
Schemas for data that is passed to PyEdsby methods.

## Message - Direct Message
```
{
    'nodetype': 4.0,
    'to': <NID of user>,
    'body': <message text>,
    'media-fill-include-integrations-integrationfiledata': <file data(?)>,
    'media-fill-include-integrations-integrationfiles': <more file data?>
}
```

## Message - Post in Class Feed
```
{
    'text': '<the message text>',
    'url': '<an optional URL, shows up as a hyperlink in Edsby>',
    'pin': 8,
    'nodetype': 4,
    'node_subtype': 0,
    'filedata': '',
    'files': '',
}
```

## Message - Reply in Class Feed
```
{
    'text': '<the message text>',
    'url': '<an optional URL, shows up as a hyperlink in Edsby>',
    'pin': 8,
    'nodetype': 4,
    'node_subtype': 23,
    'filedata': '',
    'files': '',
    'parent_nid': <parent feed item NID>,
    'parent_rid': <parent feed item RID>
}
```