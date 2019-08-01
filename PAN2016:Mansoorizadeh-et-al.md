# Author obfuscation using WordNet and language models

They believed since almost all the successful author identification approaches are based on the word frequencies, the most obvious way to obfuscate a text is to distort those frequencies. So, they chose a subset of the most frequent words for an author and replace each one with one of their synonyms. In order to select the best synonym, that considered two measures: `similarity of the original word and the synonym`, the difference between the scores (probabilities) that are assigned to the original and distorted sentences by a language model. By using similarity, they aim to select words that are similar to the original word semantically, and by using a `language model` they try to favor word usages that are common.

***Approach***:
* choose 200 most frequent words from author word usage distribution and calculate the probability of each word. `score1`
* for each selected word they generate a subset of word synonyms from WordNet(candidate words) and scored the similarity of each synonym with the original word by `Wu` and `Palmer similarity` score. `score2`
* used train a 4-gram language model on Brown corpus by KenLM toolkit to get an original sentence and obfuscated sentence difference score( after replacement of candidate word). `score3`
* calculate `score1*score2*score3` and choose the best replacement candidate to replace
* adjust the best candidate word into a sentence.

***Used tools***:
* NLTK: `used for sentence and word tokenizing and lematizing`
* KenLM: `language model for scoring sentences`
* WordNet: `used to get synonyms of each word`
* Pattern: `for adjusting word into a sentence`

Github page: https://github.com/Rahgooy/wordnet_pan
