A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameters | Usage      | Returns |
|---     |    ---   |-------|-----| -------|----------------|-------|
|GET |  /camera/ | | Get info about the camera's|[Info about all cameras](#allCamInfo)  | 
|GET | /camera/{id}/focus | boolean autoFocusOn* |  Set autofocus on/off  | [Succes](#succes) |
|    | | int position* |  A specific location to zoom to |  |
|    | | int speed* | Move the focus in with certain speed (only when position parameter is not defined)|  |
|GET | /camera/{id}/iris | boolean autoIrisOn | Set autoiris on/off | [Succes](#succes) |
|    |                    | double position    | Set a specified iris location |   |
|    | | int speed* | Change the iris in with certain speed (only when position parameter is not defined)|  |
|GET | /camera/{id}/move  | {absolute \|relative} moveType | move to a relative or absolute location | [Succes](#succes)  | 
|    |                    | double pan         | Pan location to move to | | 
|    |                    | double tilt        | Tilt location to move to | |
|    |                    | double panSpeed    | Speed to pan with | |
|    |                    | double tiltSpeed   | Speed to tilt with | |
|GET | /camera/{id}/zoom | {absolute \|relative} moveType | move to a relative or absolute location | [Succes](#succes)                 
|GET | /camera/{id}/mjpeg| int width*           | MJPEG image stream associated with the given camera  | |
|    |                   | int height*          |                  | |
|GET | /presets|String tag* |Get all presets with the specified tag|[Info about all presets](#allPresetsInfo)|
|GET | /presets/createpreset|int camera |Create a preset for the specified camera with the tags|[Succes](#succes)|
|    |               |string tags | | |
|GET | /presets/recallpreset|int presetid |Recall preset with presetid|[Succes](#succes)|
|GET | /presets/addtag|String name |Add name to the available tags|[Succes](#succes)|
|GET | /presets/removetag|String name |Remove the tag with name|[Succes](#succes)|
|GET | /presets/edit/|int presetid  |Edits the preset specified  | [Succes](#succes)|
|    |               |bool overwriteposition | | |
|    |               |bool    overwritetag | | |
|    |               |int presetid | | |
|    |               |string tags | | |
|GET | /presets/deletepreset|int id |Remove the preset with this id|[Succes](#succes)|
|GET | /presets/autocreatepresets|int camera|Automatically create presets|[JSON representation of the ids of the created presets](#idsPresets)|
|GET | /presets/autocreatesubviews||Get the subviews|[Subviews for auto creating presets](#subviews)|
|GET | /presets/autocreatepresetsstatus|int camera|Get the status of the auto preset creation|[The status of auto preset creation](#autostatus)|
|GET | /presetqueues | | Retrieve all preset queues | [Info about preset Queues](#allPresetQueueInfo) |
|GET | /presetqueues/{id}/ edit|string name |Set the name of this queue |[Succes](#succes)|
|GET | /presetqueues/{id}/ delete| |Delete this queue |[Succes](#succes)|
|GET | /presetqueues/create|String name |Create a new queue with the specified name |[Succes](#succes)|
|GET | /presetqueues/{id}/ addpreset |int position int presetid |Adds the preset at the specified position in the queue, if there's already a preset at this place this preset is moved to the right. |[Succes](#succes)|
|GET | /presetqueues/{id}/ deletepreset|int position |Deletes the preset at the specified position |[Succes](#succes)|

* Between {} is a variable
* * indicates the parameter is optional

# Examples

### Camera info <a name="allCamInfo"></a>
     {"cameras":[{"id":1, "move":true, "zoom":true, "focus":true, "iris":true, "autofocus":true, "autoiris":false, "inuse":true, }, {"id":2, "inuse":false}, {"id":3, "move":true, "zoom":true, "focus":true, "iris":true, "autofocus":false, "autoiris":false, "inuse":true}]}

### Presets info <a name="allPresetsInfo"></a>
   {"presets": [{"image":"\/static\/presets\/2_1.jpg", "cameraid":2, "name":"test", "id":1, "tags": ["test", "test2"]},    {"image": "\/static\/presets\/2_2.jpg", "cameraid":2, "name":"test3", "id":2, "tags": ["hallo","test"]},{"image": "\/static\/presets\/1_3.jpg", "cameraid":1, "name":"Tuin Overview", "id":3, "tags": ["Tuin"]}], "tags":["hallo","Tuin","test", "test2"]}

### Auto created preset ids <a name="idsPresets"></a>
   {"presetIDs": [10, 11, 12, 13, 14, 15]}

### Subviews for auto preset creation <a name="subviews"></a>
   {"SubViews": [{"topLeft": {"x": 5, "y": 15}, "bottomRight": {"x": 10, "y": 2}}, {"topLeft": {"x": 5, "y": 70}, "bottomRight": {"x": 10, "y": 25}}, {"topLeft": {"x": 10, "y": 60}, "bottomRight": {"x": 5, "y": 2}}]}

### Auto preset creation status <a name="autostatus"></a>
   {"amount_created": 5, "amount_total": 50}

### Preset Queue info <a name="allPresetQueueInfo"></a>
   {"presetqueues": [{"id":1, "name":"Test Queue", "queue": [2, 3, 5]}, {"id":2, "name":"Test Queue 2", "queue": [8, 1, 7]}]}

### Succes<a name="succes"></a>
     {"succes":"false"}
