Topic modelling refers to the task of identifying topics that best describes a set of documents. These topics will only emerge during the topic modelling process (therefore called latent). And one popular topic modelling technique is known as Latent Dirichlet Allocation (LDA).

LDA imagines a fixed set of topics. Each topic represents a set of words. And the goal of LDA is to map all the documents to the topics in a way, such that the words in each document are mostly captured by those imaginary topics.

In this assignment, I have considered below parameters to create LDA.

1.**Iterations** - Maximum number of iterations through the corpus when inferring the topic distribution of a corpus.

2.**Offset** - Hyper-parameter that controls how much we will slow down the first steps the first few iterations.

3.**eval_every** - Log perplexity is estimated every that many updates. Setting this to one slows down training by ~2x.

Now printing the topics and their composition
This output shows the Topic-Words matrix for the 6 topics created and the 3 words within each topic

(0, '0.030*"kindl" + 0.022*"read" + 0.015*"one"')        
(1, '0.021*"fire" + 0.018*"love" + 0.016*"amazon"')      
(2, '0.017*"love" + 0.016*"kindl" + 0.015*"amazon"')     
(3, '0.047*"tablet" + 0.037*"love" + 0.020*"great"')      
(4, '0.058*"great" + 0.050*"tablet" + 0.027*"love"')     
(5, '0.023*"bought" + 0.022*"kindl" + 0.021*"love"')    

From this we can see the weight of keywords. The weight represents how important a keyword in that topic.

**Coherence** - A set of statements or facts is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts.

Below are the observations of coherence scores for different values in 3 hyperparameters.


In this, I have observed that below points.
1.When iterations are less coherence score increases.
2.when offset, eval_every is more coherence value decreases.

**pyLDAvis**: It is designed to help users interpret the topics in a topic model that has been fit to a corpus of text data. The package extracts information from a fitted LDA topic model to inform an interactive web-based visualization.



