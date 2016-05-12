A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameters | Usage      | Returns |
|--------|-------|-------|-----| -------|----------------|-------|
|GET     |  /camera  | Get info about the camera's | Returns camera info. | 
|GET     | /camera/{id}/ | Get info about the camera specfied by the id | Return camera info for camera with the given id |
|GET     | /camera/{id}/focus | boolean autoFocusOn* |  Set autofocus on/off  | Success |
| | | double position* |  A specific location to zoom to | |
|GET     | /camera/{id}/focus?[autoIrisOn={boolean}]&[position={double}] | Set autoiris on/off or set a specified iris location | Success |
|GET     | /camera/{id}/move?moveType={absoulte\|relative}&pan={double}&tilt={double}&panSpeed={double}&tiltSpeed{double} | Set autoiris on/off or set a specified iris location | Success |
* Between {} is a variable of specified type 
* Between [] is optional