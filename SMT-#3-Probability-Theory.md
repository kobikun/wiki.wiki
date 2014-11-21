# SMT #3 Probabiltiy Theory
* Probability distribution
* Uniform distribution : all possible outcomes have the same uniform probabiltiy
* binomial distribution
* normal distribution
* bee curve or Gaussian distribution

### Joint Probability Distributions
 * P(D=d, C=c) => P(d,c)
* independence
 * X and Y are independence <=> x,y: P(x,y) = P(x)P(y)
 * P(6,head) = P(6) P(head) = 1/6 * 1/2 = 1/12

|  P(T,M) | rain tomorrow | no rain tomorrow |
|---------|---------------|------------------|
| rain today |  0.12      |  0.08            |
| no rain today | 0.08    |  0.72            |
* P(rain) = 0.2 : probaility that it rain on any given day is 0.20

* P(rain,rain) = 0.12
* P(rain)P(rain) = 0.2*0.2 = 0.04

### Conditional Probability Distributions
* If it rains today, how likely is it that it will rain tomorrow?
* P(y|x) = P(x,y)/P(x)
 * P(x,y) = P(y|x)*P(x)
 * Marginal distributions
* P(rain|rain) = P(rain,rain)/P(rain) = 0.12/0.2 = 0.6
* P(rain|no-rain) = P(rain,no-rain)/P(no-rain) = 0.08 / 0.8 = 0.1

### Bayes Rule
* P(x|y) = P(y|x)P(x) / P(y)
 * P(x|y) : posterior , inverse P(y|x)
 * P(x)  : prior
 * P(y)
* Bayesian model estimation
 * argmax P(M|D) = armax p(D|M)p(M)/p(D) = argmax p(D|M)p(M)
 * M : model
 * D : data sample
 
### Interpolations
* we can combine two probatility distributions p1 and p2 for the same random variable X by giving each a fixed weight and adding item.
* if we give the fir the weight 0<=(lambda)<=1
* p(x)=lp1(x)+(1-l)p2(x)

## Properites of Probabiltiy Distributions
### Mean and Variance
* Mean 
 * ![1](http://www.sciweavers.org/tex2img.php?eq=%5Cbar%20%7B%20x%20%7D%20%3D%5Cfrac%20%7B%201%20%7D%7B%20n%20%7D%20%5Csum%20_%7B%20i%20%7D%5E%7B%20%20%7D%7B%20x_%7B%20i%20%7D%20%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * 주사위 10번의 경우 => {5,6,4,2,1,3,4,3,2,4}
 * mean = 1/10(5+6+4+2+1+3+4+3+4+3+2+4)=34/10=3.4
* Variance
 * mean(평균)과의 개별사건이 얼마나 차이가 있는지를 나타냄
 * ![img](http://www.sciweavers.org/tex2img.php?eq=%7B%20%5Csigma%20%20%7D%5E%7B%202%20%7D%3D%5Cfrac%20%7B%201%20%7D%7B%20n%20%7D%20%5Csum%20_%7B%20i%20%7D%7B%20%28x_%7B%20i%20%7D-%16%20%5Coverline%7Bx%20%7D%29%20%7D%20%5E%7B%202%20%7D%18%18%1A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * sigma^2=1/10( (5-3.4)^2+...+(4-3.4)^2)=20.4/10=2.4
 * 

### Expectations and Variance
* Expectation (기대값) : the mean of a probability distribution
 * ![img](http://www.sciweavers.org/tex2img.php?eq=E%5BX%5D%3D%5Csum_%7Bx%20%5Cin%20X%7D%7Bxp%28x%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * E[X]= sum x\*p(x)

 * 100만 분의 1 가능성으로 $100,000를 얻을 수 있는 로토티켓을 산다면, 우리는 기대할 수 있는 가격을 10cent라고 한다.
 * 계산 : E[X]=100,000*(1/1,000,000)+ 0*(999,999/1,000,000) = 0.10
* Variance (분산) : probability distributions 
 * ![img_variance](http://www.sciweavers.org/tex2img.php?eq=%0AVar%5BX%5D%3D%5Csum_%7Bx%20%5Cin%20X%7D%7B%7B%28x-E%5BX%5D%29%7D%5E2p%28x%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 *  Var[X]=SUM ((X-E[X])^2\*p(X))

### Entropy
* Entropy
 * measure of disorder
 * ![entropy](http://www.sciweavers.org/tex2img.php?eq=H%28X%29%3D-%5Csum_%7Bx%5Cin%20X%7D%7Bp%28x%29log_2p%28x%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * reference : [link](http://kipid.tistory.com/entry/Entropy)
* Kullback-Leibler Divergence
 * 두 확률 모델이 얼마나 비슷한지를 비교하는데 사용
 * D(p||q)= SUM( p(x)log(p(x)/q(x))
 * 두 확률 모델 p(x)와 q(x)의 확률 분포가 다를 수록 값이 커진다. 같으면 0가 됨
 * 

### Mutual Information
* Joint entropy H(X,Y)
 * ![JE](http://www.sciweavers.org/tex2img.php?eq=H%28X%2CY%29%3D-%5Csum_%7Bx%5Cin%20X%2C%20y%5Cin%20Y%7D%7Bp%28x%2Cy%29log_2p%28x%2Cy%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* conditionary entropy
 * H(Y|X)=H(X,Y)-H(X)
* Mutual Information
 * 두개의 대상이 서로 의존적으로 나타난 정보를 의미함
 * 회사에서 A와 B 가 같이 다니는 것이 발견된다면, A를 본 횟수와 B를 본 횟수, 그리고 A,B가 동시에 나타난 횟수를 비교해봐서, 거의 항상 A나 B를 봤을때에는 AB가 같이 나타난 경우라고 생각한다면, A,B의 상호정보량은 높은것이다. => A,B는 뭔가가 있는 것(썸?)
 * 
 * ![MI](http://www.sciweavers.org/tex2img.php?eq=I%28X%3AY%29%3D%5Csum_%7Bx%5Cin%20X%2Cy%5Cin%20Y%7D%7Bp%28x%2Cy%29log%5Cfrac%7Bp%28x%2Cy%29%7D%7Bp%28x%29p%28y%29%7D%7D%20%1A%1A&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * I(X;Y) = H(X)-H(X|Y) = H(Y) - H(Y|X) = H(X)+H(Y)-H(X,Y)
* Probability table

| X\Y    | rain tomorrow  | no rain tomorrow |
|--------|----------------|------------------|
| rain today |  0.12      |    0.08          |
| no rain today |  0.08   |    0.72          |

* computation

| Measure    |   Computation       | Value |
|------------|---------------------|-------|
| H(X)=H(Y)  | -(0.2\*log2(0.2)+0.8\*log2(0.8)  | 0.722 |
| H(X,Y)     | -(0.12\*log2(0.12)+0.08\*log2(0.08)+ 0.08\*log2(0.08)+0.72\*log2(0.08) | 1.291 |
| H(Y;X)    | H(X,Y)-H(X) = 1.291-0.722 |  0.569 |
| I(X;Y)     | H(X)+H(Y)-H(X,Y) =0.722+0.722-1.291 | 0.153 |

## NLP

### 6단계
1. Phonetics/Phonology (음운론)
 * 언어의 소리에 관한 연구.
 * disconnect = dis-k&-nekt
2. Morphology(형태론)
 * 의미를 가지는 가장 작은 단위인 형태소에 관한 연구
 * 음소<음절<형태소<어절<문장<문단<문서
 * 한국어는 교착어, 다른 언어에 비해서 형태소 분석이 어려움
3. Syntax (구문론)
 * 단어들의 관계 구조에 관한 연구
 * 구문 분석기
4. Semantics (의미론)
 * 문장의 의미 분석에 대한 연구
 * I know that you and Frank were planing to disconnect me.
 * => ACTION = disconnect
 * => ACTOR = you and frank
 * => OBJECT = me
5. Pragmatics (어용론)
 * 목푤ㄹ 달성하기 위하여 말을 써야하는 방법에 관한 연구
6. Discourse (담화론)
 * Sentence와 Sentece간의 관계에 대한 연구
 * 


## Exercises
* flip a coin 10, outcome HTTHTHTHTT(H : head, T : Tails)
  * Estimate a distribution by maximum likelihood estimation.
<pre>
F=10
H=4
T=6
p(H) = 4/10 = 0.4
p(T) = 6/10 = 0.6
event x, model parameter p, P(x|p) -> likelihood L(p|x)
L(p|H) = F!/(H!T!)(p)^H(1-p)^T
p=0.4 => L(p|H)=0.250822656
</pre>
  * HHTTH
<pre>
F=5
H=3
T=2
L(p|H) = 5!/(3!2!)(0.4)^3*(1-0.4)^2 = 0.2304
</pre>

* If we roll a dice 10 times, get outcome 4,2,6,6,2,1,4,3,6,5
  * (a) mean and variance ([ref](http://ezstat.snu.ac.kr/textbook_sources/chapter_03.pdf))
<pre>
Mean : X\`= 1/10\*(4+2+6+6+2+1+4+3+6+5) = 3.9
\* 평균 : 관측치의 총합을 	관측치의 개수로 나눈것 , 평균은 같으나 관측치가 다를 수 있음
\** 평균이 2이지만, 2 , (1,3,1), (3,0,3) 일 수 있음
Variance = 1/10\*( (4-X\`)^2+...+(5-X\`)^2) = 3.09
\* 분산 : 기댓값에서 얼마나 멀어저 있는지를 관측함. 
</pre>
  * (b) Assuming a unifrom distribution, what is the expectation and variance for a dice roll?
<pre>
E[X]= SUM(x*p(x)) = (1x0.1)+(2x0.2)+(3x0.1)+(4x0.2)+(5x0.1)+(6x0.3) = 3.9
Variance = Var[X]=SUM ((X-E[X])^2\*p(X)) = 3.09

</pre>

| x | p(x) |
|---|------|
| 1 | 0.1  |
| 2 | 0.2  |
| 3 | 0.1  |
| 4 | 0.2  |
| 5 | 0.1  |
| 6 | 0.3  |

* Computations with prob. distribution
 * Prove that p(y|x) = p(y) if X and Y are independent
 * Derive the Bayes rule
<pre>
p(y|x) = p(x,y)/p(x)  --> a
x, y are independen
p(x,y) = p(x)p(y) --> b
b -> a
p(y|x) = p(x)p(y)/p(x) = p(y)
</pre>
