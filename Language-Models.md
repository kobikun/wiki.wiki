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

![ma_unigram](http://www.sciweavers.org/upload/Tex2Img_1408613384/render.png)


### Bigram Model
* 이전 단어에 대한 조건부 확률

![ma_bigram](http://www.sciweavers.org/upload/Tex2Img_1408613356/render.png)



### bigram 확률
* 최대 우도 추정 (Maximum Likelihood Estimate)

![bigram_001](http://www.sciweavers.org/upload/Tex2Img_1408613453/render.png)

![bigram_002](http://www.sciweavers.org/upload/Tex2Img_1408613484/render.png)

### 예제
```text
<s>I am sam</s>
<s>Sam I am</s>
<s>I do not like green eggs and ham</s>
```
![bigram_002](http://www.sciweavers.org/upload/Tex2Img_1408613484/render.png)
```text
P(I|</s>) = 2/3 = 0.67
P(Sam|<s>) = 1/3 = 0.33
P(am|I) = 2/3 = 0.67
P(</s>|Sam) = 1/2 = 0.5
P(Sam|am) = 1/2 = 0.5
P(do|I) = 1/3 = 0.33
```

### More 예제 : 버클리 레스토랑 프로젝트 문장
```text
can you tell me about any good cantonese restaurants close by 
mid priced thai food is what i’m looking for 
tell me about chez panisse
can you give me a lis*ng of the kinds of food that are available 
i’m looking for a good place to eat breakfast 
when is caffe venezia open during the day
...
```

* unigram
```text
i 2533
want 927
to 2417
eat 746
chinese 158
food 1093
lunch 341
spend 278
```

* 문장의 바이그램 확률
```text
P(<s> I want english food </s>) =
```
```text
P(english|want) = 0.0011
P(chinese|want) = 0.0065
P(to|want) = 0.66
P(eat|to) = 0.28
P(food|to) = 0
P(want| spend) = 0
P(I|<s>) = 0.25
```
```text
P(<s> I want english food </s>) =
  P(I|<s>)
  * P(want|I)
  * P(english|want)
  * P(food | english)
  * P(</s> | food)
  = .... = 0.000031
```
### 실제 이슈
* log space
 * underflow방지
 * 곱셈보다는 덧셈이 빠름
 
![ma_log](http://www.sciweavers.org/upload/Tex2Img_1408614277/render.png)

### Toolkits
* SRILM (http://www.speech.sri.com/projects/srilm/)

## 평가와 혼잡도
* Evaluation and Perplexity

