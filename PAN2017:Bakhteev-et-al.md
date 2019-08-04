# Author Masking using Sequence-to-Sequence Model

They used the combination of methods based either on deep learning approach or traditional methods of obfuscation. They obtain a sample of obfuscated sentences from the original one and choose the best of them using a language model.
They try to obfuscate using both traditional methods for author masking, such as synonymizing and splitting/joining sentences and obtain some modern methods based on RNN. Using deep learning they took into account the use of RNN in paraphrase generation and detection. They use LSTM-based model in Encoder-Decoder fashion.

**Approach**:
* First, split the text into sentences
* Second, paraphrase sentence until `Jaccard Similarity` score between a set of tokens from an `Original sentence` and an `Obfuscated sentence` is less than a `threshold`.

The methods that they use divided into 2 groups:\
1- Methods that change the content of the sentences, try to save the sense.\
2- Methods that change the structure and length of the sentence

**Methods that change the structure and length of the original text**:
* ***1-replace short forms for long ones***:  `'ll, 've, 'm` and etc replace with their long forms: `will, have, am` and etc
* ***2-splitting and joining sentences***: try to split sentences by coordinating `and`, `but` and subordinating `because, since, so, therefore`. In a method of joining sentences, if both sentences have a small length (range between 30 and 15 chars) they join sentences using the same conjunctions which used for splitting sentences.
* ***3-and adjustment or removal introductory phrases from sentences***: they used only general meaning phrases: `it is important to note that, anyway, in fact, also, etc.`

**Methods that change the content of the sentences**:
* ***1-Synonym replacing***: they use word embedding as a source of synonymizing. they take `k` nearest words by cosine similarity and generate `s` sentences s1, s2, ... after that sampled sentence with maximal language model score will be chosen for replacement of the synonym word. they use `k=5` and `s=100`. The LM trained on 3-gram from Shakespeare's Sonnets corpus from Project Gutenberg.

* ***2-Encoder-Decoder Approach***: this method is based on LSTM (rnn work). they train own model in an encoder-decoder way with modification of LSTM.
 
an example of the methods:
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/bakhteev_2017_examples_table.JPG)