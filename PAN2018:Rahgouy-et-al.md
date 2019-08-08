# Author Masking Directed by Author’s Style
**Abstract**:
Author verification algorithms mainly rely on learning statistical fingerprints of authors. On the other hand, most of the previous algorithms in author masking try to apply changes to the original texts blindly without considering
those finger-prints. In this work, we propose an approach that learns the author’s finger-prints and uses them to apply directed transformations and distortions to the original text. We represent author finger-prints with different statistics such as word choice distribution, sentence length preference, etc. obtained from author’s known texts. Automatic and manual evaluations of the obfuscated texts are very promising and show the effectiveness of our approach.

## Approach:
First, we learn the author’s finger-prints by calculating several global statistics from documents written by the author (same-author documents). After splitting the text to sentences, we try to distort the text using word/phrase transformations, splitting and combining sentences, and word/phrase replacements in such a way that the resulting document has different statistics compared to the statistics obtained from other documents of the same author.

we use a pre-defined lexicon to split each sentence to phrase chunks and tokens
