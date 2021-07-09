Welcome to the detection-api wiki!


The detection-api is sort of the most enjoyable part of the project. 

The goal, as it's written in the Readme file, is to create a FlaskAPI which will have an endpoint accepting HTTP POST requests. 

Why to use webAPIs, what advantages do they bring in contrast with regular Python functions?

/* answer here.
*/

When the Endpoint receives the request, it should forward the image encoded in the request payload to an interface class* that contains the method to analyze the image. This method returns a list of dictionaries, each containing the properties of the objects detected.

![Server Response](https://github.com/DimasVeliz/detection-api/blob/main/assets/img/server-response.png)

Here’s a snippet of a WebAPI containing such architecture, it’s not strictly valid Python code, but it might be illustrative enough:

![WebAPI-prototype](https://github.com/DimasVeliz/detection-api/blob/main/assets/img/api-prototype.png)