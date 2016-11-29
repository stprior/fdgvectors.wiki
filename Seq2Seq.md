#Idea

The internal state of the LSTM network before translation starts must represent the entire sentence. It should be possible to train a decoder to generate some FDG representation except for lack of annotated training data, but interesting to see  if the internal state in any way naturally reflects the structure of the higher FDG layers

#AWS Setup

Use bitfusion or similar prebuilt image. Data preparation takes several hours and doesn't use GPU so do this on a lowish-end instace (e.g. m4-xlarge) - higher disk I/O and network capacity may speed this up, but I suspect some performance tuning of the sample code startup may be possible. Training the default options for <https://github.com/stprior/tensorflow/blob/master/tensorflow/models/rnn/translate> took approx 30 hours on the lowest GPU-compute instance (p4.xlarge). Access to higher instances needs to be requested from amazon, and interestingly the spot instance price for larger instances is considerably more than the basic instance.

#High Level 

Select a small number of utterances from sample data and categorise them by some aspect of their higher level structures (i.e. one or two primitives within Illocution or Discourse Act). 
Are there clusters that match this categorisation?
Can these be used to predict the same structure for other samples?
Are there cases where this prediction would be different to one using a more commonly used parse tree?

#Details
how to extract the hidden state from the tensorflow model.
which aspect of interpersonal layer to consider
how to summarise hidden state (PCA, clustering algorithm, linear transformation)?

#Limitations:
* Similarity of French and English
* Sample text all from news sources
 