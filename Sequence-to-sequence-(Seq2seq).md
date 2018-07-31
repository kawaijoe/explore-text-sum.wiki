## How it Works
![Seq2Seq](https://github.com/kawaijoe/explore-text-sum/blob/master/images/abstractive/seq2seq-attn.png)

**Steps:**
1. Encoder is responsible for reading the source text
2. Attention Distribution helps inform the network where to look at when generating the next word
3. Vocabulary Distribution is then generated. It contains all the words in the vocabulary with an assigned probability of generation.
4. Decoder generates the word with the highest probability in the Vocabulary Distribution.

## Issues with Seq2Seq
* Reproduce factually incorrect details
  * some information

|Example 1||
|:----|:-----|
|Incorrect Generated Summary| Germany beat Argentina `3-2`|
|Original Summary| Germany beat Argentina `0-2`|
|**Example 2**|
|Incorrect Generated Summary| `John` wrote this essay |
|Original Summary| `Timothy` wrote this essay |


* Tendency to repeat itself
  * some information

|Example 1||
|:----|:-----|
|Incorrect Generated Summary| Germany beat `Germany beat Germany beat` ... |
|Original Summary| Germany beat ... |

## Running the Model
Please refer to the [Pointer-Generator's section on 'Running the Model'](https://github.com/kawaijoe/explore-text-sum/wiki/Pointer-Generator#running-the-model).

## Other Resources & Dependencies
* [Pointer-Generator Github](https://github.com/abisee/pointer-generator)
* [Pointer-Generator Blog Post](http://www.abigailsee.com/2017/04/16/taming-rnns-for-better-summarization.html)