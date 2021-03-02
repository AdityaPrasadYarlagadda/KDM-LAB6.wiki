Topic modelling refers to the task of identifying topics that best describes a set of documents. These topics will only emerge during the topic modelling process (therefore called latent). And one popular topic modelling technique is known as Latent Dirichlet Allocation (LDA).

LDA imagines a fixed set of topics. Each topic represents a set of words. And the goal of LDA is to map all the documents to the topics in a way, such that the words in each document are mostly captured by those imaginary topics.

In this assignment, I have considered below parameters to create LDA.

1.**Iterations** - Maximum number of iterations through the corpus when inferring the topic distribution of a corpus.

2.**Offset** - Hyper-parameter that controls how much we will slow down the first steps the first few iterations.

3.**eval_every** - Log perplexity is estimated every that many updates. Setting this to one slows down training by ~2x.

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/code4.PNG)

The output of LDA
Now printing the topics and their composition
This output shows the Topic-Words matrix for the 6 topics created and the 3 words within each topic

(0, '0.030*"kindl" + 0.022*"read" + 0.015*"one"')        
(1, '0.021*"fire" + 0.018*"love" + 0.016*"amazon"')      
(2, '0.017*"love" + 0.016*"kindl" + 0.015*"amazon"')     
(3, '0.047*"tablet" + 0.037*"love" + 0.020*"great"')      
(4, '0.058*"great" + 0.050*"tablet" + 0.027*"love"')     
(5, '0.023*"bought" + 0.022*"kindl" + 0.021*"love"')    

From this we can see the weight of keywords. The weight represents how important a keyword in that topic. From first review we can see top 3 keywords "kindl", "read", "one".

Once done with LDA we will be calculating coherence score.     
**Coherence** - A set of statements or facts is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts.

Below are the observations of coherence scores for different values in 3 hyperparameters.
![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/coherence%20report.PNG)

In this, I have observed that below points.      
1.When iterations are less coherence score increases.    
2.when offset, eval_every is more coherence value decreases.

From these observations, I have found iterations=50,offset=1.1,eval_every=10 as the better values for it as the coherence score is more.

**pyLDAvis visualization**: It is designed to help users interpret the topics in a topic model that has been fit to a corpus of text data. The package extracts information from a fitted LDA topic model to inform an interactive web-based visualization.

case 1:iterations=50,offset=1.1,eval_every=10

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual1.PNG)

In this the size of the circle represents the size of topic and if there is overlap it defines the similarity between the topic. On the right side it shows the keywords related to the topic.

case 2:iterations=100,offset=1.5,eval_every=20

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual2.PNG)

case 3:iterations=200,offset=0.5,eval_every=10

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual3.PNG)

case 4:iterations=25,offset=0.8,eval_every=5

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual4.PNG)

case 5:iterations=20,offset=1.2,eval_every=15

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual5.PNG)

case 6:iterations=10,offset=1.1,eval_every=10

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual6.PNG)

case 7:iterations=75,offset=2.2,eval_every=15

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual7.PNG)

case 8:iterations=250,offset=2.1,eval_every=26

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual8.PNG)

case 9:iterations=150,offset=1.2,eval_every=20

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual9.PNG)

case 10:iterations=25,offset=1.2,eval_every=25

![](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Documents/visualization/visual10.PNG)

[Github](https://github.com/AdityaPrasadYarlagadda/KDM-LAB6)

[Google Colab](https://colab.research.google.com/github/AdityaPrasadYarlagadda/KDM-LAB6/blob/main/Kdm_icp6.ipynb)

[Youtube](https://youtu.be/aFOPBVHEWtI)
