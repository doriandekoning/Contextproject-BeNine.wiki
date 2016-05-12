A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameters | Usage      | Returns |
|--------|-------|-------|-----| -------|----------------|-------|
|GET |  /camera/  | Get info about the camera's || Info about all cameras | 
|GET | /camera/{id}/ | Get info about the camera specfied by the id || Info for a specific camera |
|GET | /camera/{id}/focus | boolean autoFocusOn* |  Set autofocus on/off  | Success |
|    | | double position* |  A specific location to zoom to |  |
|GET | /camera/{id}/focus | boolean autoIrisOn | Set autoiris on/off | Succes |
|    |                    | double position    | Set a specified iris location |   |
|GET | /camera/{id}/move  | {absolute\|relative} moveType | move to a relative or absolute location | Succes | 
|    |                    | double pan         | Pan location to move to | | 
|    |                    | double tilt        | Tilt location to move to | |
|    |                    | double panSpeed    | Speed to pan with | |
|    |                    | double tiltSpeed   | Speed to tilt with | |
|GET | /camera/{id}/preset|                    |                    | Presets associated with the given camera|
* Between {} is a variable of specified type 
* * indicates the parameter is optional