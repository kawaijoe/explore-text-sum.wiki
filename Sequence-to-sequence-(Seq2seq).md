## How it Works
![Seq2Seq](https://github.com/kawaijoe/explore-text-sum/blob/master/images/abstractive/seq2seq-attn.png)

**Steps:**
1. Encoder is responsible for reading the source text
2. Attention Distribution helps inform the network where to look at when generating the next word
3. Vocabulary Distribution is then generated. It contains all the words in the vocabulary with an assigned probability of generation.
4. Decoder generates the word with the highest probability in the Vocabulary Distribution.

## Running the Model

## Other Resources & Dependencies