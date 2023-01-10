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