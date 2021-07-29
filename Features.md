## Features
Feature names in pkl|Description (Szarvas et al. 2012)
---|---|
lemma_-2<br />lemma_-1<br />lemma_0<br />lemma_1<br />lemma_2|**Stems** of the current token and the tokens in a window of size 2 (two tokens to the left and right).
pattern_prefix<br />pattern_-1<br />pattern_0<br />pattern_1|**Surface patterns** of the current token and the tokens in a window of size one (one token to the left and right). This feature describes the capitalization and other orthographic features.
prefix_3<br />prefix_4<br />prefix_5<br />suffix_3<br />suffix_4<br />suffix_5|**Prefixes and suffixes** of the current token, 3-5 characters long.
pos_-2<br />pos_-1<br />pos_0<br />pos_1<br />pos_2|**Part-of-speech** (POS) tags of the current token and the tokens in a window of size 2.
chunk_-2<br />chunk_-1<br />chunk_0<br />chunk_1<br />chunk_2|**Syntactic chunks** of the current token and the tokens in a window of size 2.

\* Szarvas et al. (2012) use an additional type of features: concatenated stem, POS, and chunk labels. This feature was not used in the current system.
