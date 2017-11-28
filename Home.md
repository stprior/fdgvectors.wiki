# fdgvectors - An experiment in combining a vectorized representation of FDG with a recurrent neural network

## Functional Discourse Grammar

See <http://home.hum.uva.nl/fdg/index.html>. FDG includes a linguistic notation and associated theories, which describe both the form of a natural language, and how it is used. It aims to be applicable to any language and so does not make assumptions about the structure or function of words etc. The model used in FDG may be useful for natural language processing because it emphasises the interaction between two communicators in a discourse above the  structure of isolated utterances.

## Embedding Vectors

Describes a technique where language structures are described as vectors in an extremely high dimensional space (e.g. one dimension per possible word), which are embedded in a more manageable space. <https://colah.github.io/posts/2015-01-Visualizing-Representations/>

## Recursive Networks

LSTM recursive networks have been shown to be effective at tasks involving sequences of symbols, and fit the problem of parsing language well. See <http://karpathy.github.io/2015/05/21/rnn-effectiveness/>. As well as a hidden layer an LSTM network includes learns how to modify internal state based on input to meet some training objective. Tensorflow includes an example sequence to sequence model for translating English to French. The model takes as input a sequence of vectors which represent words of the sentence in English, which generates input to a decoder for generating the same sentence in French. This investigation is described at [[Seq2Seq]].
