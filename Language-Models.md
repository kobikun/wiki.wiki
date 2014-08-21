# LMs
* [source](http://web.stanford.edu/class/cs124/lec/languagemodeling.pdf)

## Probabilistic LMs
* assign a probability to a sentence
* Why?
  * Machine Translation
```
P(high winds tonite) > P(large winds tonite)
```
  * Spell Correction
```
The office is about fifteen minuets from my house
P(about fifteen minutes from) > P(about fifteen minuets from)
```
  * Speech Recognition
```
P(I saw a van) >> P(eyes awe of an)
```
  * Summarization, QA, etcs.

### Golas
* 문장이나 연속된 단어열에 대한 확률을 계산함
![plm#01](https://chart.googleapis.com/chart?cht=tx&chl=P(W)=P(w_{%201%20},w_{%202%20},w_{%203%20},W_{%204%20},...,W_{%20n%20}))