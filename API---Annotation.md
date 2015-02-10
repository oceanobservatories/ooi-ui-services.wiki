#Annotations
Last modified: 02-09-2015
by: M@Campbell

###GET /annotations
* returns a list of ALL annotations

###GET /annotations/<int:id>
* returns a single annotaion from supplied id

> 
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

###POST  /annotations
* login required
* "annotation" scope required
* returns created annotations

>
	{
		'comment':'<string>',
		'title':'<string>',
		'x_pos':'<string>',
		'y_pos':'<int>',
		'instrument_name':'<string>',
		'stream_name':'<string>',
		'x_title':'<string>',
		'y_title':'<string>'
	}

### PUT /annotations/<int:Id>
* edit an individual annotation
* login required
* "annotation" scope required or user who created original annotation

>
	{
		'comment': '<string>',
		'title':'<string>'
	}


### DELETE /annotation/<int:id>
* will delete an annotation by id
*  login required
* "annotation" scope required
