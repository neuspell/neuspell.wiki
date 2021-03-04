# Papers:

- [Ribeiro et al. 2020, Beyond Accuracy: Behavioral Testing of NLP models with CheckList](https://github.com/marcotcr/checklist)
- [Sun et al. 2020, Adv-BERT: BERT is not robust on misspellings! Generating nature adversarial samples on BERT](https://arxiv.org/abs/2003.04985)
- [Morris et al. 2020, TextAttack: A Framework for Adversarial Attacks, Data Augmentation, and Adversarial Training in NLP](https://arxiv.org/pdf/2005.05909.pdf)   
- [makcedward/nlpaug](https://github.com/makcedward/nlpaug#quick-demo) and [nlpaug/example/textual_augmenter.ipynb](https://github.com/makcedward/nlpaug/blob/master/example/textual_augmenter.ipynb)

# Potential Extensions:

- Noising Pipeline
  - Easy noising: Modularize and make API available as part of neuspell. Maybe call them ProbNoiseMaker, WordNoiseMaker, RandomNoiseMaker, RandomNoiseMaker2, ShortenNoiseMaker (for realize->relize, removing vowels), DoubleletterNoiseMaker. See this [reference](https://github.com/makcedward/nlpaug/blob/master/example/textual_augmenter.ipynb).
  - Smart noising: What shouldn’t be noised; also to be marked as UNK 
      - named entities
      - numbers plus punctuations (1937-45)
      - only punctuations (, !!! -) or only numbers ($ 55)
      - URLs (http://xyz.abc)
      - Abbreviation Types (BERT, ELMo, TIF)
  - More functionality: Create `TextAugmenter` module which has two functionality- (1) Able to create different noisy versions of the input text (eg. character displacements, keyboard keys distance-based replacement, prob-noise based replacement, dictionary-based replacement, etc.), (2) Able to create meaningful paraphrases or similar texts (eg. synonyms replacement, phrase replacement, etc.). (1) is useful to create more robust NLP models while (2) can have potential use-cases in a low-resource setting. 
     ```
     from neuspell import BertChecker
     from neuspell import TextAugmenter
     ```
  - References: 
     - https://github.com/QData/TextAttack#transformations
     - https://github.com/makcedward/nlpaug/blob/master/example/textual_augmenter.ipynb
     - https://github.com/makcedward/nlpaug#quick-demo
  - Miscellaneous
     - Along with ADD, DELETE, SUB, REPLACE at character level, can we also do something at word level? Ex: `modelis → model is/models`, `fron tof → front of`
     - Additional kinds of spelling mistakes can be: https://github.com/murali1996/spell-correction/wiki/Ideas-and-Thoughts#train--test-data
     - Finetune BERT with only full-words at the softmax output. Have UNK for no changes, RMV for removing a sub-token, because for a “.... o ly ...”, we might have two sub-words: [o, ly]. We can simply do seq modeling with o->RMV and ly->only which is predicted based on the context. Think something like this for word splitting as well? `heis-> [he, is]`. Requires- dataset augmentation, noising strategies. Examples: £183,000 → and 183,000, ??? → ? ? ?
     - Also see https://en.wikipedia.org/wiki/Commonly_misspelled_English_words#Apostrophes



- Inference Pipeline
  - List of mistakes left out not corrected in BEA datasets
  - Not just spacy tokenization! Upon splitting, correct and combine them back. Eg. `pos-proccessing → post - processing → post-processing`
`strt-up → start - up → start-up`

- Training pipeline
  - Why not also include random noise (with first and last chars too altered?!) along with prob and word?

-More notes [here](https://docs.google.com/document/d/1LlFzqGqBejwbve9npfB_YKBALppbrllYf65GZ5LJfII/edit)