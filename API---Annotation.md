## Annotation API

#### GET /annotations
List all annotations.

#### GET /annotations/<int:id>
Get a single annotation by id.

```json
{
    "annotations": [
        {
            "comment": "test", 
            "created_time": "Thu, 05 Feb 2015 11:44:14 GMT", 
            "field_x": null, 
            "field_y": null, 
            "id": 1, 
            "instrument_name": null, 
            "modified_time": "Thu, 05 Feb 2015 11:44:14 GMT", 
            "pos_x": null, 
            "pos_y": null, 
            "stream_name": null, 
            "title": "Test Annotation", 
            "user_name": 1
        }
    ]
}

```

Login Required, Scope Required (annotate)
### POST /annotations





