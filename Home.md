# Authorship Obfuscation

**Table of contents**
- PAN2016 Author Masking
- PAN2017 Author Masking
- PAN2018 Author Masking

# PAN2016 Author Masking:: Overview of the Author Obfuscation: Attacking the State of the Art in Authorship Verification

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


