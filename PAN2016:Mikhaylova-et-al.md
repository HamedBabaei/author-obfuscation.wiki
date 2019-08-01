#  SU@PAN’2016: Author Obfuscation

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