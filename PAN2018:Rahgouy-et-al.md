# Author Masking Directed by Author’s Style
**Abstract**:
Author verification algorithms mainly rely on learning statistical fingerprints of authors. On the other hand, most of the previous algorithms in author masking try to apply changes to the original texts blindly without considering
those finger-prints. In this work, we propose an approach that learns the author’s finger-prints and uses them to apply directed transformations and distortions to the original text. We represent author finger-prints with different statistics such as word choice distribution, sentence length preference, etc. obtained from author’s known texts. Automatic and manual evaluations of the obfuscated texts are very promising and show the effectiveness of our approach.

## Approach:
First, we learn the author’s finger-prints by calculating several global statistics from documents written by the author (same-author documents). After splitting the text to sentences, we try to distort the text using word/phrase transformations, splitting and combining sentences, and word/phrase replacements in such a way that the resulting document has different statistics compared to the statistics obtained from other documents of the same author. Also, we use a pre-defined lexicon to split each sentence into phrase chunks and tokens.

* 1-Word/Phrase Replacement
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/rahgouy_2018_alg.JPG)

**The replacement candidates are obtained from either WordNet or Word2Vec**
* 2-Contraction Transformation: We follow the method used in `PAN2017:Castro et al` to transform contractions to expanded form and vise versa.
* 3-Sentence Length Alteration: According to GLAD, sentence length is a deciding factor in authorship verification. As a result, we consider it as a component of the author’s style. If the author prefers short sentences, we try to combine
consecutive sentences using and connector to increase the average length in the obfuscated text. In contrary, when author prefers long sentences, we search for connectors (e.g. words with CC POS-tag) in each long sentence and split it to two sentences

## a few example:
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/rahgouy_2018_examples.JPG)