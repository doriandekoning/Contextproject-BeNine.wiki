A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameter | Parameter Type | Usage      | Returns |
|--------|-------|------------| -------|----------------|-------|
|GET     |  /camera  | | | Get info about the camera's | Returns camera info. | 
|GET     | /camera/{id}/ | | | Get info about the camera specfied by the id | Return camera info for camera with the given id |
|GET     | /camera/{id}/focus | [autoFocusOn] | {boolean}] | Set autofocus on/off or set a specified focus location | Success |


|  | [position] | {double} |  |
|GET     | /camera/{id}/focus?[autoIrisOn={boolean}]&[position={double}] | Set autoiris on/off or set a specified iris location | Success |
|GET     | /camera/{id}/move?moveType={absoulte\|relative}&pan={double}&tilt={double}&panSpeed={double}&tiltSpeed{double} | Set autoiris on/off or set a specified iris location | Success |
* Between {} is a variable of specified type 
* Between [] is optional