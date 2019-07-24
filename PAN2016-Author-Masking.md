# Overview of the Author Obfuscation: Attacking the State of the Art in Authorship Verification

The impact of 3 obfuscators on the performance of a total of 44 authorship verification approaches has been measured and analyzed and the best-performing obfuscator successfully impacts the decision-making process of the authorship verifiers on average in about 47% of the cases.

**Brennan and Greenstadt** who asked 12 laymen, writers, to mask their writing style and to imitate another author’s style. The obtained results indicate that non-professional writers are capable of influencing their style to a point at which automatic authorship attribution performs no better than random. These results have been later replicated by Brennan et al. [link to dataset page!](https://psal.cs.drexel.edu/index.php/Main_Page).

Also **Almishari et al.** [3] obfuscate the reviews of 40 Yelp users, where up to 5 reviews per user were obfuscated many times over on Mechanical Turk. After obfuscation, the success rate at attributing obfuscated reviews to the correct user dropped from 95% to 55 %.

And a few approaches used Machine Translation systems too.

### Evaluation
* **safe**, if its obfuscated texts can not be attributed to their original authors anymore.
* **sound**, if its obfuscated texts are textually entailed by their originals.
* **sensible**, if its obfuscated texts are well-formed and inconspicuous.

The safety of an obfuscation approach depends on it withstanding three kinds of attacks: 
* **(1) manual authorship analyses**: can only be done by trained forensic linguists
* **(2) automatic authorship analyses**:  the implementations of 15 of the most influential authorship attribution approach are available for evaluation [here](https://github.com/search?q=authorship+attribution+user:pan-webis-de).
* **(3) deobfuscation attacks**: include attempts to undo the effects an obfuscation approach has on a text.

***Measuring obfuscation impact*** which uses for automatic authorship analyses calculated as a bellow algorithm:

1- Let `da` denote a document written by the author `a`.\
2- let `DA` denote a set of documents written by authors from the set of all authors `A`.\
3- `D = (du, DA)` is an instance of an authorship problem, where `du` is a document written by an unknown author `u`. and `DA` is a set of documents of known authorship

``` I remain on page 7:: Measuring obfuscation impact.```

