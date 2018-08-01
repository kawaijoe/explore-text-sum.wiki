## How it Works
![LexRank](https://github.com/kawaijoe/explore-text-sum/blob/master/images/extractive/lexrank.PNG)
Uses TextRank with an Additional Metric, Term Frequency - Inverse Document Frequency ([TF-IDF](http://www.tfidf.com/)) to score the sentences

## Running the Model
The original [Github](https://github.com/miso-belica/sumy/blob/dev/sumy/summarizers/lex_rank.py) code for the LexRank model have been modified by the authors of this repository for the smooth processing of multiple data and to run different NLP combinations. The LexRank codes can be retrieved from the following [folder](https://github.com/kawaijoe/explore-text-sum/tree/master/extractive%20models/LexRank).

The [LexRank Notebook](https://github.com/kawaijoe/explore-text-sum/blob/master/extractive%20models/LexRank/run_lexrank.ipynb) shows how the different LexRank NLP combinations were ranned.

## Other Resources & Dependencies
* [Link to LexRank's GitHub](https://github.com/miso-belica/sumy)