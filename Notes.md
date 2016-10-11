**To make the POST command work with Adafruit and the httpclient library**
* add a http.print(<post data>) after the endRequest() call
* add a header entry for the lenght of the post data
  * http.sendHeader("Content-Length", postData.length());
* add the 4 parameters in the post data eventhough only the "value" really mean something (might not be required)
* add the following 2 header entries to define the content format and the accepted return format:
  * http.sendHeader("Content-Type", "application/json");
  * http.sendHeader("Accept", "application/json");



