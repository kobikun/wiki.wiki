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
 * 100만 분의 1 가능성으로 $100,000를 얻을 수 있는 로토티켓을 산다면, 우리는 기대할 수 있는 가격을 10cent라고 한다.
 * 계산 : E[X]=100,000*(1/1,000,000)+ 0*(999,999/1,000,000) = 0.10
* Variance (분산) : probability distributions 
 * ![img_variance](http://www.sciweavers.org/tex2img.php?eq=%0AVar%5BX%5D%3D%5Csum_%7Bx%20%5Cin%20X%7D%7B%7B%28x-E%5BX%5D%29%7D%5E2p%28x%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 *  Var[X]=E[(X-E[X])^2]

### Entropy
* Entropy
 * measure of disorder
 * ![entropy](http://www.sciweavers.org/tex2img.php?eq=H%28X%29%3D-%5Csum_%7Bx%5Cin%20X%7D%7Bp%28x%29log_2p%28x%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
 * reference : [link](http://kipid.tistory.com/entry/Entropy)

### Mutual Information
* Joint entropy H(X,Y)
 * ![JE](http://www.sciweavers.org/tex2img.php?eq=H%28X%2CY%29%3D-%5Csum_%7Bx%5Cin%20X%2C%20y%5Cin%20Y%7D%7Bp%28x%2Cy%29log_2p%28x%2Cy%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* conditionary entropy
 * H(Y|X)=H(X,Y)-H(X)
* Mutual Information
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
