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
* 우리들의 언어모델은 좋은문장보다 나쁜문장을 선호하나?
  * "실제" 또는 "빈번하게 관쵤되는" 문장에 대해서 높은 확률
  * "비문법적인" 또는 "드문하게 관촬되는" 문장보다?
* 학습 집합에 대해서 우리 모델의 파라미터를 학습한다.
* 우리가 보지 못한 데이터(unseen data)에 대한 모델의 성능을 테스트한다.
  * **test set** 은 train set와는 구별되는 unseen dataset이다.
  * **evaluation metric**은 우리가 만든 모델이 테스트셋에서 얼마나 잘 동작하는지를 알려준다.
  
  
## N-gram 모델의 외적인 평가(extrinsic evaluation)
* 모델 A, B를 비교하기 위한 최고 평가는
  * 각 모델을 작업에 투입한다.
```text
오타 교정, 음성 인식, 기계 번역 
```
  * 작업을 실행하고, A,B에 대한 정확도를 얻는다.
```
얼마나 오타가 적절하게 교정되었는가?
얼만나 단어가 적절하게 번역되었는가
```
  * A, B의 적확도를 비교하라

## N-gram모델의 외부 평가의 어려움
* 외부 평가
  * 시간이 걸림 : 몇일 몇주가 걸릴수 있음
* 그래서!
  * 내부 평가를 해야함 : perplexity(혼잡도)
  * 나쁜 근사치
```text
테스트 데이터가 학습데이터처럼 보이지 않다면,
그래서,  **일반적으로 오직 '파일럿 실험'에서 유용하다**
```
* 그래도 생각하기엔 도움이 됨

## Perplexity의 직관
* Shannon Game
  * 우리는 다음으로 오는 단어를 얼마나 잘 예측할수 있나?
```text
I always order pizza with ceese and ___
The 33rd President of the US was ___
I saw a ___
--------------------------------------
mushrooms 0.1
pepperoni 0.1
anchovies 0.01
...
fried rice 0.0001
...
and 1e-100
```
  * Unigram은 이런 경우엔 끔찍하다(왜?)
* 텍스트에서의 좋은 모델은?
  * 실제 나타나는 단어에 대해 높은 확률이 할당될수 있는 모델

## Perplexity
* 최고의 언어모델은 'unseen' 테스트 셋에 대해서 최고로 예측을 잘하는 모델이다.
  * P(sentence) : highest
* Perplexity : 단어들 수에 의해 정규화 된, 테스트 셋의 역확률이다.

![perplexity](http://www.sciweavers.org/upload/Tex2Img_1408622369/render.png)

Chain rule 

![perplexity_chain_rule](http://www.sciweavers.org/upload/Tex2Img_1408622572/render.png)

For bigram
![perplexity_bigram](http://www.sciweavers.org/upload/Tex2Img_1408622634/render.png)

* **최소화하는 혼잡도(Perplexity)는 확률을 최대화하는 것과 같다. **


## 혼잡도에 대한 셰넌 게임의 직관
* Josh goodman
* '0,1,2,3,4,5,6,7,8,9' 숫자를 인지하는 일은 굉장히 어렵다.
	* Perplexity 10
* 마이크로 소프트의 이름들(30,000)개를 인식하는 것도 어렵다.
	* Perplexity = 30,000
* 시스템이 인식해야 한다면?
	* ...
* 혼잡도는 Weighted equivalent branching factor
  * equivalent : 등가
  * branching factor : 분기계수
## 분기계수로서의 혼잡도
* 문장을 임의의 숫자로 구성되어 있다고 가정하자
* 각 숫자로 인해 P=1/10로 표현되는 모델을 따르는 이 문장의 혼잡도는?
![sample](http://www.sciweavers.org/upload/Tex2Img_1408676468/render.png)
```latex
PP(W)=P(w_1 w_2 ... w_N)^{- \frac{1}{N} } 
= (\frac{ 1^N}{10})^{-\frac{1}{N}}
= {\frac {1}{10}}^{-1}
= 10
```

## Lower Perplexity = Better Model
* 학습 : 38백만 단어, 테스트 : 1.5백만 단어 WSJ
```text
Unigram : Perplexity = 962
Bigram : Perplexity = 170
Trigram : Perplexity = 109
```


# Smoothing
## 스무싱에 직관
* sparse statistics
```text
P(w|denied the)
3 allegations
2 reports
1 claims
1 request
7 total
```
* generalized better
```text
P(w|denied the)
2.5 allegations
1.5 reports
0.5 clains
0.5 request
2 other
7 total
```
## Add-one estimation
* Laplace smoothing 이라고함
* +1을 취함
* 단지 모든 수에 +1을 함
* MLE ![mle](http://www.sciweavers.org/upload/Tex2Img_1408676934/render.png)
```latex
P_{MLE}=(w_i|w_{i-1})=\frac{c(w_{i-1},w_i)}{c(w_{i-1})}} 
```
* Add-1 ![mle_add1](http://www.sciweavers.org/upload/Tex2Img_1408676992/render.png)
```latex
P_{Add-1}=(w_i|w_{i-1})=\frac{c(w_{i-1},w_i)+1}{c(w_{i-1})+V}} 
```

* 

  
