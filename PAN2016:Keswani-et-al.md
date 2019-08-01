# Author Masking through Translation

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
