# Author Masking using Sequence-to-Sequence Model

They used the combination of methods based either on deep learning approach or traditional methods of obfuscation. They obtain a sample of obfuscated sentences from the original one and choose the best of them using a language model.
They try to obfuscate using both traditional methods for author masking, such as synonymizing and splitting/joining sentences and obtain some modern methods based on RNN. Using deep learning they took into account the use of RNN in paraphrase generation and detection. They use LStM-based model in Encoder-Decoder fashion.

**Approach**:
* First, split the text into sentences
* Second, paraphrase sentence until `Jaccard Similarity` score between a set of tokens from an `Original sentence` and an `Obfuscated sentence` is less than a `threshold`.


