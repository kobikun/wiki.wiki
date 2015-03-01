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

