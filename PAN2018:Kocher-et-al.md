# UniNE at CLEF 2018: Author Masking
The approach mainly focuses on retaining high soundness and sensibleness in the obfuscated texts with the reduced set of modifications. To improve the safety, rules with a high probability of correctness are applied by attacking the feature frequencies. Depending on the writing style in the comparable documents of an author, a feature is either increased or decreased in the masked text.
```
## Authorship Verification models to consider:
* Carvel (the best-performing verification approach at PAN 2015)
* GLAD (Groningen Lightweight Authorship Detection)
* Authorid (model using Bayes, imposters, and sparse representation)
* AuthorIdentification-PFP (a universal background approach based on random forest with increased generalization)
```
## Dataset
* first 105 problems had less than 1000-word tokens(<5000 characters)
* next 50 problems contained almost 4000-word tokens(>20000 characters)
* and the last 50 problems were small gain with less than 500-word tokens(<2000 characters)

The different problem also originated from different genres. There were extracts from scientific books, personal and topical essays, self-evaluations, reviews, passages from novels, poems, and plays.

## Approach:
They compare the frequency of a feature in original and same-author texts. If the feature is more frequent in original, then they try to increase it even more in the masked text to make is more dissimilar from the same-author text. If no condition of any rule is met, then the obfuscated text is the same-author text as the original.\\
Overview of the obfuscation rules can be seen in the bellow Table(Table-1):
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/kocher_2017_rules.JPG)

a few examples:

|Rule#|original|obfuscated|
|---|---|---|
|#3| [...] a lot of stress **is being put** on language skills [...]| [...] a lot of stress **is put** on language skills [...]| 
|#4| All this information **is stored** for each customer [...]| All this information **is being stored** for each customer [...]|
|#5|**very good**|**excellent** or **superb**|
|#6|**excellent** or **superb**|**very good**|
|#7|[...] Marie **started introducing** them|[...] Marie **introduced** them|
|#15|[...] which **the author of the editorial** seems to imply |[...] which **the editorial author** seems to imply|
|#19, #20|**excellences**|**excelllences**|
|#19, #20|**excellences**|**excelences**|

* In rule 5 and 6 they use a dictionary look-up with 142 entries of the format `very X` and for each, they have 1 or 2 synonyms. (Table-3)
* for Rule#7 due to the transformation of the verb, it is possible that this rule does not produce perfectly a sensible obfuscation. As an example, `spinning` => `spinned` and `reading` => `readed`

## Results(Table-2):
![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/kocher_2017_results.JPG)

## Table-3: Dictionary List

![](https://github.com/HamedBabaei/author_obf/blob/master/wiki_files/kocher_2017_dictionary.JPG)