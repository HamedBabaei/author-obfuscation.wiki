# Table of Content
* 1.Overview of the Author Obfuscation
* 2.Mansoorizadeh et al
* 3.Keswani et al
* 4.Mikhaylova et al

# 1.Overview of the Author Obfuscation: Attacking the State of the Art in Authorship Verification

The impact of 3 obfuscators on the performance of a total of 44 authorship verification approaches has been measured and analyzed and the best-performing obfuscator successfully impacts the decision-making process of the authorship verifiers on average in about 47% of the cases.

**Brennan and Greenstadt** who asked 12 laymen, writers, to mask their writing style and to imitate another author’s style. The obtained results indicate that non-professional writers are capable of influencing their style to a point at which automatic authorship attribution performs no better than random. These results have been later replicated by Brennan et al. [link to dataset page!](https://psal.cs.drexel.edu/index.php/Main_Page).

Also **Almishari et al.**  obfuscate the reviews of 40 Yelp users, where up to 5 reviews per user were obfuscated many times over on Mechanical Turk. After obfuscation, the success rate at attributing obfuscated reviews to the correct user dropped from 95% to 55 %.

And a few approaches used Machine Translation systems too.

### Evaluation
* **safe**, if its obfuscated texts can not be attributed to their original authors anymore.
* **sound**, if its obfuscated texts are textually entailed by their originals.
* **sensible**, if its obfuscated texts are well-formed and inconspicuous.

The safety of an obfuscation approach depends on it withstanding three kinds of attacks: 
* **(1) manual authorship analyses**: can only be done by trained forensic linguists
* **(2) automatic authorship analyses**:  the implementations of 15 of the most influential authorship attribution approach are available for evaluation [here](https://github.com/search?q=authorship+attribution+user:pan-webis-de).
* **(3) deobfuscation attacks**: include attempts to undo the effects an obfuscation approach has on a text.

The soundness of an obfuscation approach depends on its ability to transfer the semantics of an original text to its obfuscated version.\
The sensibleness of an obfuscation approach depends on its ability (1) to create readable, ideally grammatically well-formed text, and (2) to hide the fact that a given obfuscated text has been obfuscated.

# 2.Mansoorizadeh et al: Author obfuscation using WordNet and language models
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

# 3.Keswani et al: Author Masking through Translation
For the purpose of masking the identity of the author, they use a simple translation-based approach. From the source language (English), the text is translated to an intermediate language before it gets finally translated back to English.

***Approach***:

They translated an English sentence to French using Google translate and then use Bing translate to get the German sentence which will then be translated to English using Yandex and it was so fair translation but they got an error in TIRA due to a lot of API calls required by such a system. Finally, they opted to train their own translation models using Moses SMT toolkit. They used German and French as the intermediate languages: 
```
English -> German -> French -> English.
```
They used the Europarl corpus for training which provides parallel translations where one of the languages is English. Also, they created the German-French corpus using the English-German and English-French corpus. And they used a randomly selected subset of 100K sentences per language pair for training the translation model and tuned the model with another 5K randomly sampled sentences.

***Used tools and corpus***:

* translation API provided by Google Translate
* Yandex and Microsoft Bing Translate for performing a part of the intermediate translations
* Moses SMT toolkit
* Europarl corpus

***their evaluation table***:

![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/keswani_2016_results_table.JPG)

# 4.Mikhaylova et al: SU@PAN’2016: Author Obfuscation
This approach consists of three main steps: 
the first one is an evaluation of different metrics in the text that can indicate authorship; 
the second one is the application of various transformations so that those metrics of the target text are adjusted towards the average level, while still keeping the meaning and the soundness of the text; 
as a final step, they added random noise to the text.


***Approach***:

***1-calculating text metrics***:
1. Average sentence word count;
2. Punctuation to word count ratio;
3. Stop words to word count ratio;
4. Type-token ratio;
5. POS to word count ratio: measured for four part-of-speech groups: nouns, verbs,
adjectives, and adverbs;
6. Words in all capital letters to word count ratio;
7. Count of each word in the text.

Calculation of “average values” that were obtained by calculating the average for the above metrics on the training corpus and a corpus of several public domain books from Project Gutenberg.

**Project Gutenberg** books:
- The Adventures of Sherlock Holmes by Sir Arthur Conan Doyle
– History of the United States by Charles A. Beard and Mary R. Beard
– Manual of Surgery Volume First: General Surgery by Alexis Thomson and Alexander Miles. Sixth Edition.
– War and Peace, by Leo Tolstoy

***2-Text Transformations***:
1. *Splitting or merging sentences*: Merging is done by adding a random connecting word (and, as, yet) and randomly inserting punctuation - comma (,) or semicolon (;). splitting is also done if counts of noun and verb in the sentence so far they replace the `and` with `,` and capitalize the next word first letter.

2. *Stop Words*: there are 2 kinds of transformation which done by regarding the stop words: (1) Removing stop words that carry little to no information. (2) Replacing stop words with their alternatives or with phrases with the same meaning.

3. *Spelling*: if the spelling score of documents is high or low: (1) To increase the spelling score they apply spelling correction. (2) To decrease the score, they use a dictionary to insert common mistakes in the text.

4. *Punctuation*: If the punctuation use is above average, they remove all punctuation used within the sentence except: `,` `;` `:`.  and if the punctuation used is bellow average: (1) randomly insert comma or semicolon before prepositions (2) inserting redundant symbols using the following schema:
```
! can be replaced with one of [!, !!, !!!]
? can be replaced with one of [?, ??, ???, ?!?, !?!]
```

5. *Word Substitution*: replace the most or the least common words with synonyms. If the document type-token ratio is above average, most words used in the document are randomly replaced with their synonym or hypernym. else, they randomly replace the least used words with their definition from WordNet.

6. *Paraphrase Corpus*: replace phrases from the text with their substitutions from a paraphrase corpus(Paraphrase Database- short version of PPDB) 

7. *UppercaseWords*: all uppercase letters are substituted with lowercase ones if the word is in upper case and is shorter then three symbols.

***3-Noise***:
1. *Switching British and American English*: Randomly changing words from British to American English and vice versa.
2. *Inserting random functional words*:  Randomly selected functional words are inserted at the beginning of the sentence. (The words are taken from a discourse marker vocabulary).

***4-General Transformations***:
1. Replacing short forms
2. Replacing numbers with words
3. Replacing equations: symbols are being replaced if an equation is found: + (plus), - (minus), * (multiplied by), / (divided by), = (equals), > (greater than), < (less than), <= (less than or equal to), >= (greater than or equal to).
4. Replace symbols and abbreviations with words: as an example; % (percent), @ (at), abbreviations of person titles (such as Prof., Mr., Dr., etc.)
5. Simple transformations with regular expressions:  `"(\w+) of (\w+)" is replaced with "\2’s \1"` This will slightly change the stop words rate

* they experimented with Machine Translations too, and their manual evaluation of the text obtained with machine translation shows that very often the meaning of the obfuscated text differs from the original text.

***Used Tools and corpus***:
* NLTK
* Paraphrase Database- short version of PPDB

***Results from obfuscation with transformations***
![transformation tables](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/mihaylova_2016_transformation_tables.JPG)