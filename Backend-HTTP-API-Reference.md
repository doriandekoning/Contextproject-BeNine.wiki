A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameters | Usage      | Returns |
|--------|-------|-------|-----| -------|----------------|-------|
|GET |  /camera/ | | Get info about the camera's|[Info about all cameras](#allCamInfo)  | 
|GET | /camera/{id}/focus | boolean autoFocusOn* |  Set autofocus on/off  | [Succes](#succes) |
|    | | int position* |  A specific location to zoom to |  |
|    | | int speed* | Move the focus in with certain speed (only when position parameter is not defined)|  |
|GET | /camera/{id}/iris | boolean autoIrisOn | Set autoiris on/off | [Succes](#succes) |
|    |                    | double position    | Set a specified iris location |   |
|    | | int speed* | Change the iris in with certain speed (only when position parameter is not defined)|  |
|GET | /camera/{id}/move  | {absolute\|relative} moveType | move to a relative or absolute location | [Succes](#succes)  | 
|    |                    | double pan         |"{\"succes\":\"false\"}"; Pan location to move to | | 
|    |                    | double tilt        | Tilt location to move to | |
|    |                    | double panSpeed    | Speed to pan with | |
|    |                    | double tiltSpeed   | Speed to tilt with | |
|GET | /camera/{id}/zoom|  | {absolute\|relative} moveType | move to a relative or absolute location | [Succes]                 
|GET | /camera/{id}/preset|                    |                    | Presets associated with the given camera|
|GET | /camera/{id}/mjpeg| int width*           | Width to resize to                    | MJPEG image stream associated with the given camera|
|    |                   | int height*          | Height to resize to                   | |
|GET | /presets/edit/|int presetid  |Edits the preset specified  | [Succes](#succes)|
|    |               |bool overwriteposition | | |
|    |               |bool    overwritetag | | |
|    |               |int presetid | | |
|    |               |string tags | | |
|GET | /presetqueues | | Retrieve all preset queues | [Info about preset Queues](#allPresetQueueInfo) |
|SET | /presetqueues/{id}/setname|string name |Set the name of this queue |[Succes](#succes)|
|SET | /presetqueues/{id}/addpreset|int place |Adds the preset in the queue at the specified place, if there's already a preset at this place this preset is moved to the right. |[Succes](#succes)|
|SET | /presetqueues/{id}/deletepreset|int place |Deletes the preset in the queue at the specified place |[Succes](#succes)|
* Between {} is a variable
* * indicates the parameter is optional

# Examples

### Camera info <a name="allCamInfo"></a>
     {"cameras":["{\"id\":0, \"pan"\":10.4, \"tilt\":-3.4,    \\"streamlink\":\"tuincam.bt.tudelft.nl\\\/mjpg\\\/video.mjpg\"}", "   {\"id\":1,\"streamlink\":\"tuincam.bt.tudelft.nl\\\/mjpg\\\/video.mjpg\"}"]}
### Preset Queue info <a name="allPresetQueueInfo"></a>
   {"presetqueues": [{"id":1, "name":"Test Queue", "queue": [{"place": 1, "preset":2}, {"place": 2, "preset":3}, {"place": 2, "preset":5}]}, {"id":2, "name":"Test Queue 2", "queue": [{"place": 1, "preset":8}, {"place": 2, "preset":1}, {"place": 2, "preset":4}]}]

### Succes<a name="succes"></a>
     "{\"succes\":\"false\"}"
