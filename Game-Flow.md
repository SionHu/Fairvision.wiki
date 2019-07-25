### Introduction   
The entire game flow consists of 3 phases: phase01(a&b), phase02, and phase03. Phase01a, phase01b, and phase03 are accomplished by the crowd workers, while phase02 will be done at the back end.  
Each section shows different version of our game flow design in the course of development. The latest version should always be positioned at the top of this page.   

### 2019 Spring Semester (Jan - May)
The original idea of our game flow design can be referred to several gamification research papers. However, the paper that affects our design the most is the [ESP Game](https://en.wikipedia.org/wiki/ESP_game) introduced and described in their published paper [_Labeling Images with a Computer Game_](http://ael.gatech.edu/cs6452f13/files/2013/08/labeling-images.pdf) in 2004.  
The game flow can be divided into 3 phases: 
- phase01: Collect Attributes
- phase02: Reduce Redundancy 
- phase03: Define Biases. 

**Phase01: Collect Attributes:**  
1. 4 randomly selected images from the dataset will be shown to the player.   
Player is asked to input a phrase that describes similarities found in the corresponding images. 
2. When player is done, hit next button and another 4 images will be shown. 
3. An example is shown below: 
<p align="center">
<img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p01.png" width="700"/></p>

**Phase02: Reduce Redundancy:**  
1. Different list of inputs will be shown in the form of lists. 
2. Player is asked to create a card of one category (meaning all phrases describe the same thing) and drag the phrases in the lists shown above into one card. 
3. When one round of phrases are merged into one category card, the title of the card will be put into the database and all the phrases this card contains will be removed in the database. 
4. An example is shown below: 
<p align="center"><img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p02.png" width="700"/></p>

**Phase03: Define Biases:**
1. All the final phrases from the previous phase will be converted into a statement.
2. Player is asked to use common sense to answer the binary question of the statement. 
3. If the answer is yes, **0** will be added into the weight of the statement; if no, **-1** will be added. 
4. An example is shown below:   
<p align="center"><img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p03.png" width="700"/></p>

**Defects:** 
Shown from the [experiments results](), we found the following defects that need to reconsidered in our design: 
1. Let players reduce redundancies is impractical. People tend to skip list of words when there are too many content. 
2. Too much free-will in phase01 making the inputs low-quality. 


