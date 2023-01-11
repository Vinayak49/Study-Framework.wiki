Fuzzy String Search

Proposed in 1973 to improve time complexity for FUZZY STRING searches.
Walter Austin Burkhard and Robert M. Keller

Earlier, every mispelled word had to be matched with every word in dictionary.

First we need to understand Levenshtein distance method
1. Replace  Drill -> drill     D replaced by d
2. Remove   Reel -> eel        R removed
3. Add      car-> care         e added 
all example are 1 Levenshtein distance away.

There cant be two children with same Levenshtein distance

### Problem Statement
A string matching algorithm is needed which can match two strings even if they are not exactly same but are close to same.

### Origin
BK tree or Burkhard-Keller tree was invented by Walter Austin Burkhard and Robert M. Keller in the year 1973.

### Journey
1. Journey of BK trees started with a problem when a mis-spelled string had to be checked if it is correct or not.
2. Earlier, if a string is misspelled, it had to be checked with all the possible words in the dictionary to check its correctness by the system.
3. But this was very time consuming.
4. This was the time when **Fuzzy search** was introduced.
5. Unlike normal search where we find either the string is exactly matched with other string or not, we do a fuzzy search. 
6. Fuzzy search is like matching a string with other even if they are not exactly matching.

### Use cases
1. It helps in spell checking.
2. It helps in predictive text selection.
3. It helps in predictive text.

### Features
1. It can do the Fuzzy search.
2. It can find the correctness of word even without checking the whole list. This improves complexity.

### Limitations
1. Even with tree data structure BK trees has to search 17% to 60% of the vocabulary. 
2. This make it slow and opens a scope for even faster algorithms.

### Alternatives
1. Symspell = Faster in terms of time.
2. LinSpell = Better in terms of memory utilisation.

A blog comparing different fuzzy search algorithms.
 https://towardsdatascience.com/symspell-vs-bk-tree-100x-faster-fuzzy-string-search-spell-checking-c4f10d80a078#:~:text=Use%20SymSpell%2C%20if%20speed%20is,magnitude%20faster%20than%20Norvig's%20algorithm.


![image](https://user-images.githubusercontent.com/112470914/211891899-99be6e1d-0fc3-41a6-aba9-0cb29d0317a1.png)


