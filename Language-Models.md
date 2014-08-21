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

* 다음에 올 단어의 확률

![prob_next_word](https://chart.googleapis.com/chart?cht=tx&chl=P(w_5|w_1,w_2,w_3,w_4))

* Language Model 

![langauge_mode](https://chart.googleapis.com/chart?cht=tx&chl=P(W)%20%20or%20%20P(w_{%20n%20}|w_{%201%20},w_{%202%20},...,w_{%20n-1%20}))

### P(W) 계산하는 방법
* joint probability

P(its, water, is, so , transparent, that)

* Chain Rule Probability

### Chain Rule
* 조건부 확률에 대한 것.
* 일반적으로
```
P(A,B,C,D) = P(A)P(B|A)P(C|A,B)P(D|A,B,C)
```
* 체인 룰 

![chain_rule_genera](https://chart.googleapis.com/chart?cht=tx&chl=P(x_1,x_2,x_3,...,x_n)=P(x_1)P(x_2|x_1)P(x_3|x_1,x_2)..P(x_n|x_1,...,x_{n-1}))

* 문장에서 단어의 결합확률을 계산하는 체인룰

![chain_rule_sentence](https://chart.googleapis.com/chart?cht=tx&chl=P(w_{%201%20},w_{%202%20},..,w_{%20n%20})=\prod_{%20i%20}^{}{P(w_i|w_1w_2...w_{i-1})})

```text
P("its water is so transparent")=
  P(its)*P(water|its)*P(is|its water) 
  * P(so|its water is) * P(transparent|its water is so)
```

### 이런 확률을 예측하려면(계산)
* 단지 카운트하고 나누면 되는 것인가?
```
P(the|its water is so transparent that)=
Count(its water is so transparent that the) / Count( its water is so transparent that)
```


* 안되요!!! 
* 데이터가 충분하지 못함

### Markov Assumption
단순화한 추정

```
P(the|its water is so transparent that) =~ P(the|that)
```

또는

```
P(the|its water is so transparent that) =~ P(the | transparent that)
```

* 즉
![markov_assumption](https://chart.googleapis.com/chart?cht=tx&chl=P(w_1,w_2,..,w_n)\approx%20\prod%20_{i}^{}{P(w_i|w_{i-k}...w_{i-1})})

* 다른말로하자면, 각 항목의 곱으로 근사할수 있음

!{ma_02](https://chart.googleapis.com/chart?cht=tx&chl=P(w_i|w_1w_2...w_{i-1})\approx%20P(w_i|w_{i-k}...w_{i-1}))


### Unigram Model

![ma_unigram](https://chart.googleapis.com/chart?cht=tx&chl=P(w_{%201%20},w_{%202%20},..,w_{%20n%20})\approx%20\prod%20_{%20i%20}^{%20}{%20P(w_i)})


### Bigram Model
* 이전 단어에 대한 조건부 확률

![ma_bigram](https://chart.googleapis.com/chart?cht=tx&chl=P(w_{%20i%20}|w_{1},w_{2}..,w_{%20i-1%20})\approx%20\prod%20_{%20i%20}^{%20}{%20P(w_i|w_{i-1})})






