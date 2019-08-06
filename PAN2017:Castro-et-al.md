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

* **Synonym substitution**: they use UKB sense disambiguation algorithm to obtain the words synset used in the sentence. Having for each word synset with which it is used in the context obtained from semantic FreeLing. They replace synonym with an unused synonym in context. first in the list selected.

|Sentence Type| Sentence |
|---|---|
|original| This is a rather complex `topic` to discuss, why I `have` `chosen` three main `subjects` to `concentrate` on: Would the `curiosity` `decrease` and `lead` to less `use` of narcotics, if the drugs were `legalized`?|
|simplified| This is a rather complex `issue` to discuss, why I `sustain to` `pick out` three main `issue` to `center` on: Would the `wonder` `diminish` and `extend` to less `employment` of narcotics, if the drugs were `decriminalized`?|

* **Sentence Simplification**: They use simplification and decomposition system that they made for Spanish and they try its rules for English( simple rules only ). simplifications are:\
- They simplified elements in parentheses, where no Name Entities appears inside.
- elimination of discourse markers, which used a manually build dictionary.
- elimination of apposition, divided into 2 patterns. pattern 1  appositions will correspond to phrase or fragment of text where a NE appears first and next it's an explanation after a comma. patter 2 appositions will correspond when the explanation of the NE appears first and then the NE. in both cases they eliminate explanation. 

Example of parentheses simplification:

|Sentence Type| Sentence |
|---|---|
|Original|Use a pointed stick(a pencil with the lead point broken off works well) or a similar tool|
|Simplified|Use a pointed stick or a similar tool|

Example of discourse markers elimination:

|Sentence Type| Sentence |
|---|---|
|Original|Basically, my job involves computer skills.|
|Simplified|My job involves computer skills.|

Example of apposition pattern 1 elimination:

|Sentence Type| Sentence |
|---|---|
|Original|Athena, goddess of wisdom, helped the Greeks in the battle.|
|Simplified|Athena helped the Greeks in the battle.|

**A few errors**:

Example of deletion of the phrases between commas:

|Sentence Type| Sentence |
|---|---|
|Original| Well, it's the rules, you know |
|Simplified| Well you know |

Example of word substitution by synonyms:

|Sentence Type| Sentence |
|---|---|
|Original| Oh--you--yes! |
|Simplified| buckeye state -- you -- yes! |


***Used Tools***:
* FreeLing 4.0