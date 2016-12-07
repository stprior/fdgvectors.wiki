
Functional Discourse Grammar is normally used to describe the production of spoken language in a way that is comparable across widely differing languages. I believe it could be valuable in parsing natural language using RNNs, and if this is successful could be used to support language generation using the similar networks and planning algorithms

The FDG notation can be viewed as a sequence of vector representations. 

Other implementations of language processing seem to use either very fixed structures which must be designed based on a specific language when it is spoken correctly, or very open ended structures which are difficult to interpret. FDG could be used to support an open ended structure but where relevant semantic information is represented with some consistency across languages.

Spoken language supports two independent goals - that of communicating information (States of Affairs) and that of social interaction - reinforcing social bonds and hierarchies. Some languages have explicit dependencies on the relative social status of the Speaker and Listener. Standard English does not have such distinctions in lexical content though it may in spoken language, and through tone. This makes context so important in interpreting language - even something like sarcasm affects how communicated content should be interpreted. FDG representations have Interpersonal and Semantic layers in parallel which can be trained with different goals,

A stack of LSTM cells could represent the interaction between these different layers. By modifying the standard LSTM cell algorithm you could have base layers which interpret one way, and higher layers differently, (allowing for changes in order between different layers?)

As a proof of concept, instead of using word embedding vectors directly to represent words, a bottom layer LSTM could learn to predict the end of a word. As well as the standard output, this cell can generate (Initial Cell State x (1 - Forget Gate)) to output the state information forgotten at the end of a word. This is concatenated with the original input (?) and fed to another LSTM cell which is simultaneously being trained to predict the end of a sentence. 

 
