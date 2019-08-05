# Author Masking By Sentence Transformation

They proposed a method that performs transformations in sentences, with an unsupervised approach, without any previous data of the author or linguistic characteristics of a document collections. They make syntactic and semantic changes using dictionaries and semantic resources, as well as syntactic rules for sentence simplification. below figure shows the architecture of the proposed approach.
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/castro_2017_architecture.JPG)

***Proposed Approach***:\
They use Freeling to a pre-processing and linguistic analysis of the documents. Initially, the text is segmented into lexical tokens and subsequently is performed the Part of Speech Tagging in each of the sentences. The last 2 stages were the Name Entities Recognition( used for simplification )and Word Sense Disambiguation(WSD) to identify the sense of the words used in a text. for WSD they used the UKB algorithm which available in FreeLing. 

* **Contraction replacement**: they used a dictionary of contractions which manually build with searching different resources in the web. if the author uses more contraction than his expansion they replace all used contraction by their expansions and vice versa for expansion. bellow table shows examples.

|Contractions|Expansion|
| --- | --- |
|Don't|Do not|
|He's|Hi is|
|I'd|I had|

* **Synonym substitution**: they use UKB sense disambiguation algorithm to obtain the words synset used in the sentence.

* **Sentencee Simplification**:

***Results***:


***Used Tools***:
* FreeLing 4.0