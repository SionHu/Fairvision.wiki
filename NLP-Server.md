### Introduction of NLP Server
The NLP server is a Flask based application running on Google Cloud that reduces redundancy between different questions as well as reduce redundancy between answers. For example the system can detect that. "What is the color of the dog ?" is the same as "The dog is what color ?" Similarly for answers the system can detect "The dog is brown" is the same as "The dog's color is brown."

#### Frameworks/Modules Used
The application is built using the following tools - 
* Flask - Framework to build the application
* Python - Language of choice. V3.6+
* SpaCy - NLP of choice to compare the answers and questions to each other.

#### Structure of Application / Dataflow
