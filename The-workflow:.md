

A Client makes a POST request -> FlaskEndPoint receives it -> within the endpoint we call the AnalizeImage function provided by our api_analyzer of choice -> the list of dictionaries containing the extracted information is returned by the EndPoint as its response.


Once this is all clear, we can start working. If any questions until now, leave them here:
/*
*/


We will proceed, by implementing these concrete classes of the ImageAnalizerInterface. One for darknet and the Other one for TensorFlow. Once we complete that, we will simply import them in our detection-api repository.
