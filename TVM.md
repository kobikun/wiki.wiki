* https://tvm.apache.org/about

* Apache TVM
  *  CPUs, GPUs, 특별한 가속기들을 위한 개방형 딥 러닝 컴파일러 스택(Open Deep Learning Compiler Stack)이다.
  * 생산성에 포커싱한 딥러닝 프레임웍들과 효율,성능을 기반으로하는 하드웨어 백엔드간의 차이를 줄이는 것에 목적을 두고있음

* 주된 기능들
  *  Keras, MXNet, Pytorch, Tensorflow, CoreML, DarkNet같은 딥러닝 모델들을 다양한 하드웨어 백엔드에서 최소한의 배포가능한 모듈로 컴파일한다.
  * 더 나은 성능으로 더 많은 백엔드에서 텐서 연산을 자동으로 생성하고 최적화하는 인프라이다.

![tvm stack](https://tvm.apache.org/images/main/tvm-stack.png)

* TVM은 2가지 레벨의 최적화를 제공한다.
  * high level operator fusion, layout transformation, 메모리 관리와 같은 작업을 수행하는데 그래프 계산 최적화를 제공
  * 그리고나서, 텐서 연산자를 최적화하는 tensor operator 최적화와 code generation layer 수행 