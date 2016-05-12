A more specific endpoint is used. So for example if a /hello and a /hello/world/ are available and a call is made to /hello/world/its the /hello/world/ endpoint is used.


| Method | EndPoint | Parameter | Parameter Type | Usage      | Returns |
|--------|----------|------------| ------------|-------|      |

|GET     | /camera/{id}/focus?[autoIrisOn={boolean}]&[position={double}] | Set autoiris on/off or set a specified iris location | Success |
|GET     | /camera/{id}/move?moveType={absoulte\|relative}&pan={double}&tilt={double}&panSpeed={double}&tiltSpeed{double} | Set autoiris on/off or set a specified iris location | Success |

* Between {} is a variable of specified type 
* Between [] is optional