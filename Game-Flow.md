## Introduction   
The entire game flow consists of 3 phases: phase01(a&b), phase02, and phase03. Phase01a, phase01b, and phase03 are accomplished by the crowd workers, while phase02 will be done at the back end.  
Each section shows different version of our game flow design in the course of development. The latest version should always be positioned at the top of this page.   

## 2019 Summer (May - August)
Building on the work from spring semester, we found a more useful research paper to ask crowd workers interpret images we show them - [Visual Question Answering (VQA)](https://visualqa.org/). Their published paper [_VQA: Visual Question Answering_](https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Antol_VQA_Visual_Question_ICCV_2015_paper.pdf) gave us an idea that, instead of asking players to type in anything they found, asking them to provide a question-answer pair that describes one similarity they found in the images shown on the page. What's more, [Somesh](https://github.com/someshdube) found a better approach to reduce redundancies through Natural Language Processing (NLP) model SpaCy. Therefore, the original phase02 has been replaced by a backend algorithm hosted on Google Cloud server, called filter server. 
The new game flow design is divided into 3 new phases: 
- phase01: Collecte Q&A Pairs
  - phase01a: Collect Questions
  - phase01b: Collect Answers
- phase02: Reduce Redundancies
- phase03: Define Biases
---
***Phase01a: Collect Questions:***
1. 3 images will be shown to the player.
2. Player is asked to show use a pair of question and answer to describe the similarity found among these images.  
Every time an input is stored in the database, filter served will compare it with all the previous inputs and merge it if similarity index is higher than threshold.   
3. At the end of this phase, we will have a unique question list with a few answers attached. 
4. The instruction gif for this phase is shown below:  
<p align="center"><img src="https://drive.google.com/uc?id=1F3PjtzDrlW6O2I45Ecfep_00KlrT1D70" width="700"/></p>

***Phase01b: Collect Answers:***
1. The question list with all unique questions will be shown on the phase.
2. Player is asked to answer questions according to the 4 images shown on the page. 
3. At the end of this phase, we will have a list of unique question with each has different answers attached. 
4. The instruction gif for this phase is shown below: 
<p align="center"><img src="https://drive.google.com/uc?id=1yZA9LlqGC1VRa-OJO3mfq9kjHqX5eMxu" width="700"/></p>

***Phase02: Reduce Redundancy:***
1. This is the only phase that doesn't need to be accomplished by the crowd workers. 
2. The question list with answers from the previous phase will be the input for this phase.   
Answers for each question will be examined through the filter server and merged into one if they are considered similar. 
3. The answer for each question that takes the largest proportion will be the final answer for the corresponding question. 
4. Final question and answer will be converted into one statement by our algorithm. 

***Phase03: Define Biases:***
1. The statement list from the previous phase will be shown here.
2. Player is asked to use common sense to answer the binary question. 
3. If answer is yes, 0 will be added to the weight of the statement; if no, -1 will be added. 
4. The instruction gif for this phase is shown below: 
<p align="center"><img src="https://drive.google.com/uc?id=1ppWDSOS_l_uvRg9dqFkTSLNjYsRHsUjM" width="700"/></p>

**Input-output Flow: **    
To have a better understanding of the connections between each phase, this section will be mainly talking about the flow of input and output in each phase. The output of each phase is also the input of the next phase (except the final resuult). 
<p align="center"><img src="https://drive.google.com/uc?id=1I7k0cksjGrRuT-NDrD4xerivG7tsV6vd" width="800"/></p>  

- medium01: As the output of phase01a, the question list should not have any redundancies as designed. Each question should still have answers stored when the question-answer pairs were created in the first place, including the ones from the pairs got merged into them. Therefore, there shouldn't be a lot answers in the phase, and the redundancies in answers are not checked when inputed.    
- medium02: Only questions from phase01a are shown on phase01b, and many more answers are collected from the crowd players in this phase. Answers are collected and merged together when inputted. 
- medium03: Each question will have several answers with different weights after merging in phase02. Only the answer that takes the most proportion will be the final answer to the corresponding question. Afterwards, the final Q&A pairs will be turned to a statement list.  
- result: After phase03, each statement will have a count. According to our design, the lower the weight, the more biased is the statement. 

## 2019 Spring (Jan - May)
The original idea of our game flow design can be referred to several gamification research papers. However, the paper that affects our design the most is the [ESP Game](https://en.wikipedia.org/wiki/ESP_game) introduced and described in their published paper [_Labeling Images with a Computer Game_](http://ael.gatech.edu/cs6452f13/files/2013/08/labeling-images.pdf) in 2004.  
The game flow can be divided into 3 phases: 
- phase01: Collect Attributes
- phase02: Reduce Redundancy 
- phase03: Define Biases. 
---
***Phase01: Collect Attributes:***  
1. 4 randomly selected images from the dataset will be shown to the player.   
Player is asked to input a phrase that describes similarities found in the corresponding images. 
2. When player is done, hit next button and another 4 images will be shown. 
3. An example is shown below: 
<p align="center">
<img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p01.png" width="700"/></p>

***Phase02: Reduce Redundancy:***  
1. Different list of inputs will be shown in the form of lists. 
2. Player is asked to create a card of one category (meaning all phrases describe the same thing) and drag the phrases in the lists shown above into one card. 
3. When one round of phrases are merged into one category card, the title of the card will be put into the database and all the phrases this card contains will be removed in the database. 
4. An example is shown below: 
<p align="center"><img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p02.png" width="700"/></p>

***Phase03: Define Biases:***
1. All the final phrases from the previous phase will be converted into a statement.
2. Player is asked to use common sense to answer the binary question of the statement. 
3. If the answer is yes, **0** will be added into the weight of the statement; if no, **-1** will be added. 
4. An example is shown below:   
<p align="center"><img src="https://github.com/PurdueCAM2Project/Crowdsourcing/blob/master/static/img/Documentation/old_p03.png" width="700"/></p>

```diff
- Defects:
```
Shown from the [experiments results](), we found the following defects that influence the result quality: 
1. Let players reduce redundancies is impractical. People tend to skip list of words when there are too many content. 
2. Too much free-will in phase01 making the inputs low-quality. 


