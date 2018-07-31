## What is Evaluation Metrics?
After implementing a model and getting some output, summaries in this case, the next step is to find out how effective is the model based on some metric. Evaluation of a summary is a difficult task because there is no ideal summary for a document or a collection of documents and the definition of a good summary is an open question to a large extent. 

Additionally, human evaluation can be bias and costly. However, there is still a need for a standard evaluation metric to score and compare the models, the one commonly used for text summarization is the ROUGE metric.

## ROUGE Score
ROUGE stands for Recall-Oriented Understudy for Gisting Evaluation. It includes measures to automatically determine the quality of a summary by comparing it to other (ideal) summaries created by humans. The measures count the number of overlapping units such as n-gram, word sequences, and word pairs between the computer-generated summary to be evaluated and the ideal summaries created by humans. 

It uses the [ROUGE](http://www.aclweb.org/anthology/W04-1013) system of metrics which works by comparing an automatically produced summary or translation against a set of reference summaries (typically human-produced). ROUGE is one of the standard ways to compute the effectiveness of auto-generated summaries. There are many different ROUGEs metrics, however we only used ROUGE-N & ROUGE-L, to understand how it works you can [read this article](http://rxnlp.com/how-rouge-works-for-evaluation-of-summarization-tasks/#.W1_YV9IzaUk).

## ROUGE 2.0 Package
This was performed by using the ROUGE 2.0 package. Head over [here](https://github.com/RxNLP/ROUGE-2.0) for the installation guide.