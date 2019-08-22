# Authorship Obfuscation
## Survey of participant approaches
|#|Team| Approach Notes| Ave Imp|
|---|---|---|---|
| 1 |Castro-2017 | transformations in sentences with an unsupervised approach(without any previous data) + They make syntactic and semantic changes using dictionaries and semantic resources + syntactic rules for sentence simplification +  Name Entities Recognition(used for simplification) + Word Sense Disambiguation(WSD) to identify the sense of the words + They had: **1)Contraction replacement**(vice versa rule), **2)Synonym substitution**(replace words that used most in text with different synonym_they use UKB sense disambiguation algorithm to obtain the words synset used in the sentence), **3)Sentence Simplification**(remove elements in parentheses if not contain NE_remove  discourse markers_elimination of apposition) |0.4495|
| 2 |Mihaylova-2016| 3 main steps: **1-calculation of metrics that can indicate authorship**(using Project Gutenberg books) **2-various transformations to adjust metrics of the target text are adjusted towards the average level**(Splitting or merging sentences_Stop Words_Spelling_Punctuation_Word Substitution_Paraphrase Corpus_UppercaseWords_ ) **3-adding random noise**(Switching British and American English_Inserting random functional words)  + **they also add General Transformations**(Replacing short forms_Replacing numbers with words_Replacing equations_Replace symbols and abbreviations with words_Simple transformations with regular expressions)|0.3901 |
| 3 |Keswani-2016| A simple translation-based approach + Translation through `English -> German -> French -> English` + translation models using Moses SMT toolkit | 0.3736|
| 4 |Rahgouy-2018| learn the author’s finger-prints by calculating several global statistics from document + After splitting the text to sentences, Distroid text using: **1)Word/Phrase Replacement** (WordNet + Word2Vec) **2)Contraction Transformation**(`PAN2017:Castro et al`) **3)Sentence Length Alteration**| 0.3531|
| 5 |Bakhteew-2017| **Seq-2-Seq approach** + split the text into sentences then paraphrase sentence until Jaccard Similarity score between a set of tokens from an Original sentence and an Obfuscated sentence is less than a threshold + 2 methods used: **1)Methods that change the content of the sentences**(replace short forms for long ones_splitting and joining sentences_adjustment or removal introductory phrases) **2)Methods that change the content of the sentences**(Synonym replacing[word embedding as a source of synonymizing]_Encoder-Decoder Approach[LSTM based approach])|0.2491|
| 6 |Mansoorizadeh-2016|Distort author words frequencies + They chose a subset of the most frequent words and replace them with their synonyms + They used the advantage of KenLm score, WordNet score(wu), and author word usage distribution probability scores |0.1523|
| 7 | Kocher-2018|This approach mainly focuses on retaining high soundness and sensibleness in the obfuscated texts with the reduced set of modifications + They use 20 rules to apply to the text and they also used hand made synonyms to replace with specific words_rules and details discussed in their page( which exist in this wiki)|0.2180|

## ***Results***:

World ranking of seven obfuscators, including those submitted to PAN 2016 and PAN 2017, against sets of 44 authorship verification approaches submitted to PAN 2013 through PAN 2015. In addition, we provide the scores achieved with our legacy measures::

![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/overview2018_table3.JPG)


World ranking of seven obfuscators, including those submitted to PAN 2016 and PAN 2017, against sets of 34–39 authorship verification approaches submitted to PAN 2013 through PAN 2015. We note the scores for the original data and for the two experiments, each with an additional 40 mock verifiers::

![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/overview2018_table4.JPG)