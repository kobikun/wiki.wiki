* Source : http://www.chokkan.org/software/crfsuite/ by Naoki Okazaki
# Tutorial on Chunking Task (ko)
## 테스크 설명
* 텍스트 청킹은 텍스트를 구문적으로 상관성 있는 단어 부분으로 나누는 것.
* 예)
 * "He reckons the current account deficit will narrow to only # 1.8 billion in September"
 * [NP He] [VP reckons ] [NP the current account deficit ] [VP will narrow ] [PP to ] [NP only # 1.8 billion ] [PP in ] [NP September ] .
 * NP : Noun Phrase(명사구)
 * VP : Verb Phrase(동사구)
 * PP : Prepostional Phrase(전치사구)
* 이 테스크는 "Sequential labeling" 업무
* 텍스트의 토큰순서들에 대해서 "라벨"순서로 채우는 것.
* chunk(토큰의 Span)을 라벨로서 나타내기 위해 IOB2 표기법을 사용함
 * I : Inside of a chunk
 * B : Begin of a chunk
 * O : 청크에 해당되지 않는 것들(out of a chunk)

```text
B-NP He
B-VP reckons
B-NP the
I-NP current
I-NP account
I-NP deficit
B-VP will
I-VP narrow
B-PP to
B-NP only
I-NP #
I-NP 1.8
I-NP billion
B-PP in
B-NP September
O    .
```
* 본 튜토리얼의 목적은 주어진 문장(토큰의 순서열)에 청크라벨을 예상하는 모델을 CRFsuite를 이용하 빌드하는 것

## Training and testing
* CoNLL 2000 shared task에서 배포하는 training & testing data를 사용함
* example 디렉토리 밑에 스크립트로 가능하다.
```text
$ cd example
$ wget http://www.cnts.ua.ac.be/conll2000/chunking/train.txt.gz
$ wget http://www.cnts.ua.ac.be/conll2000/chunking/test.txt.gz
$ less train.txt.gz
... (snip) ...

London JJ B-NP
shares NNS I-NP
closed VBD B-VP
moderately RB B-ADVP
lower JJR I-ADVP
in IN B-PP
thin JJ B-NP
trading NN I-NP
. . O

At IN B-PP
Tokyo NNP B-NP
, , O
the DT B-NP
Nikkei NNP I-NP
index NN I-NP
of IN B-PP
225 CD B-NP
selected VBN I-NP
issues NNS I-NP
was VBD B-VP
up IN B-ADVP
112.16 CD B-NP
points NNS I-NP
to TO B-PP
35486.38 CD B-NP
. . O

... (snip) ...
```
* 문장세트의 데이터 구성은 다음과 같다.
 * 단어 열 : London, shares
 * PoS : JJ, NNS
 * Chunk Label : B-NP, I-NP
 * delimiter : space

## Feature(attribute) 생성
* 학습과 테스트의 전처리 과정
* 데이터에서 단어(아이템)의 특성을 설명하는(표현하는) 속성들을 추출함
* CRFsuite는 내부적으로 데이터 셋안에 속성들로 부터 자질들을 생성함
* 기계학습과정에서 가장 중요함 : 자질 설계(Feature Design)이 라벨링 정확도에 가장 큰 역할을 하기 때문
* 여기서는 19가지 종류의 속성을 이용함
 * w[t-2], w[t-1], w[t], w[t+1], w[t+2] : 5 unigram
 * w[t-1]w[t], w[t]w[t+1] : 2 bigram
 * pos[t-2], pos[t-1], pos[t], pos[t+1], pos[t+2], : 5 unigram Pos-Tag
 * pos[t-2]|pos[t-1], pos[t-1]|pos[t], pos[t]|pos[t+1], pos[t+1]|pos[t+2], : 4 bigram Pos-Tag
 * pos[t-2]|pos[t-1]|pos[t], pos[t-1]|pos[t]|pos[t+1], pos[t]|pos[t+1]|pos[t+2] : 3 trigram PoS Tag
* 설명
 * w[t], pos[t] : 현재 위치의 단어와 part-of-speech tag.

```text
        He PRP B-NP
        reckons VBZ B-VP
  t --> the DT B-NP
        current JJ I-NP
        account NN I-NP
```
* 속성들
 * w[-2]=He, w[-1]=reckons, w[0]=the, w[1]=current, w[2]=account
 * w[-1]|w[0]=reckons|the , w[0]|w[1]=the|current
 * pos[-2]=PRP, pos[-1]=VBZ, pos[0]=DT, pos[1]=JJ, pos[2]=NN
 * pos[-2]|pos[-1]=PRP|VBZ, pos[-1]|pos[0]=VBZ|DT, pos[0]|pos[1]=DT|JJ, pos[1]|pos[2]=JJ|NN
 * pos[-2]|pos[-1]|pos[0]=PRP|VBZ|DT, pos[-1]|pos[0]|pos[1]=VBZ|DT|JJ, pos[0]|pos[1]|pos[2]=DT|JJ|NN
* "name=value" 같은 컨벤션은 따르지않음. -> 속성이름과 그것의 가중치롤 사용되기 때문

* CRFsuite는 속성을 TAB('\t') 로 구분함
* 구현이 어렵지 않음
```bash
$ zcat train.txt.gz | ./chunking.py > train.crfsuite.txt
$ zcat test.txt.gz | ./chunking.py > test.crfsuite.txt
$ less train.crfsuite.txt
... (snip) ...

B-NP    w[0]=He w[1]=reckons    w[2]=the        w[0]|w[1]=He|reckons    pos[0]=P
RP      pos[1]=VBZ      pos[2]=DT       pos[0]|pos[1]=PRP|VBZ   pos[1]|pos[2]=VB
Z|DT    pos[0]|pos[1]|pos[2]=PRP|VBZ|DT __BOS__
B-VP    w[-1]=He        w[0]=reckons    w[1]=the        w[2]=current    w[-1]|w[
0]=He|reckons   w[0]|w[1]=reckons|the   pos[-1]=PRP     pos[0]=VBZ      pos[1]=D
T       pos[2]=JJ       pos[-1]|pos[0]=PRP|VBZ  pos[0]|pos[1]=VBZ|DT    pos[1]|p
os[2]=DT|JJ     pos[-1]|pos[0]|pos[1]=PRP|VBZ|DT        pos[0]|pos[1]|pos[2]=VBZ
|DT|JJ
B-NP    w[-2]=He        w[-1]=reckons   w[0]=the        w[1]=current    w[2]=acc
ount    w[-1]|w[0]=reckons|the  w[0]|w[1]=the|current   pos[-2]=PRP     pos[-1]=
VBZ     pos[0]=DT       pos[1]=JJ       pos[2]=NN       pos[-2]|pos[-1]=PRP|VBZ 
pos[-1]|pos[0]=VBZ|DT   pos[0]|pos[1]=DT|JJ     pos[1]|pos[2]=JJ|NN     pos[-2]|
pos[-1]|pos[0]=PRP|VBZ|DT       pos[-1]|pos[0]|pos[1]=VBZ|DT|JJ pos[0]|pos[1]|po
s[2]=DT|JJ|NN
I-NP    w[-2]=reckons   w[-1]=the       w[0]=current    w[1]=account    w[2]=def
icit    w[-1]|w[0]=the|current  w[0]|w[1]=current|account       pos[-2]=VBZ
     pos[-1]=DT      pos[0]=JJ       pos[1]=NN       pos[2]=NN       pos[-2]|pos
[-1]=VBZ|DT  pos[-1]|pos[0]=DT|JJ    pos[0]|pos[1]=JJ|NN     pos[1]|pos[2]=NN|NN
     pos[-2]|pos[-1]|pos[0]=VBZ|DT|JJ        pos[-1]|pos[0]|pos[1]=DT|JJ|NN  pos
[0]|pos[1]|pos[2]=JJ|NN|NN
I-NP    w[-2]=the       w[-1]=current   w[0]=account    w[1]=deficit    w[2]=wil
l       w[-1]|w[0]=current|account      w[0]|w[1]=account|deficit       pos[-2]=
DT      pos[-1]=JJ      pos[0]=NN       pos[1]=NN       pos[2]=MD       pos[-2]|
pos[-1]=DT|JJ   pos[-1]|pos[0]=JJ|NN    pos[0]|pos[1]=NN|NN     pos[1]|pos[2]=NN
|MD     pos[-2]|pos[-1]|pos[0]=DT|JJ|NN pos[-1]|pos[0]|pos[1]=JJ|NN|NN  pos[0]|p
os[1]|pos[2]=NN|NN|MD

... (snip) ...
```
* token size
```text
$ zcat train.txt.gz | wc -l
  220663
$ wc -l train.crfsuite.txt
  220663 train.crfsuite.txt
```