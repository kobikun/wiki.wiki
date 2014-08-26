# ML
* [source](http://blog.acronym.co.kr/420)

* 기계학습 : 컴퓨터가 학습할 수 있도록 알고리즘과 기술을 개발하는 분야
  * 패턴인식 , 예측
* Training Set
  * 학습데이터
  * 어떤 알고리즘도 데이터의 양을 이길 수 없음
  * 양이 깡패임
* Target Vector : T
  * 실제 결과 값

## 종류

### Supervised Learning
* Training Set으로 함수를 유추해 내기 위한 기계학습 방법
* 입력값의 결과 값을 미리 알고 있는 경우
* Classification : 주어진 입력 값이 어떤 종류의 값인지 표시하는 것
* Regresssion : 유추된 함수에서 연속적인 값을 출력하는 것

### Unsupervised Learning
* 입력값에 대한 결과값, 즉 target vector가 주어져 있지 않은 경우
* 밀도를 측정하고 시각화하는 것과 연관을 가짐
* Clustering

### Reinforcement Learning
* good doc, bad dog
* 상태 인지 결과에 따라 보상을 얻게 되는 것을 의미함
* 보상을 최대화 하는 행동으로 정의되는 정책을 찾는 것

## Simple Example
* Polynominal curve fitting

![asdf](http://latex.codecogs.com/gif.latex?X%5Cequiv%20%28x_1%2C...%2Cx_n%29%5ET)

* T : column vector
* X에 대응하는 target vector 인 t는

![t](http://latex.codecogs.com/gif.latex?t%5Cequiv%20%28t_1%2C...%2Ct_n%29%5ET)

* curve fitting : X를 잘 연결해서 하나의 곡선을 만들어 주는 것

![curve_fitting](http://cfile4.uf.tistory.com/image/261E443B5158266C16CCB0)

![poly](http://latex.codecogs.com/gif.latex?y%28x%2Cy%29%3Dw_0%20&plus;%20w_1x&plus;w_2x%5E2&plus;...&plus;w_Mx%5EM%3D%5Csum%20_%7B%20j%3D0%20%7D%5E%7BM%20%7D%7Bw_jx%5Ej%20%7D)

* M : 차수
* w : weight , w를 잘 계산하면 실제 결과와 근사하게 됨
* w를 최소화하는게 중요함 -> error function 을 만들 수 있음

![error](http://latex.codecogs.com/gif.latex?E%28w%29%3D%5Cfrac%20%7B%201%7D%7B2%20%7D%20%5Csum%20_%7B%20n%3D1%20%7D%5E%7BN%20%7D%7B%5C%7By%28x_n%2Cw%29-t_n%5C%7D%5E2%7D)

* 분산이나 표준편차 계산하듯. 실제 결과값인 taget vector에서의 예측치의 거리를 거리를 계산하고 잇음
* M : 다항식의 차수, 너무 클경우 overfitting됨
  * M =0, M=3에서의 곡선이 다름

![graph_a](http://cfile21.uf.tistory.com/image/182DE13B515829610D74A8)

* N : training set
  * 데이터의 양이 많을 수록 좋은 결과를 얻게 됨 : 많은 케이스를 커버할수 있으므로

![graph_training_set](http://cfile8.uf.tistory.com/image/1126F64A515829720C1E43)
