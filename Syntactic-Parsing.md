# Syntactic Parsing in NLP

* 구문 분석 : Syntactic Parsing
* Syntactic  Parsing
 * 문장을 구성하는 단어들간의 문법 관계를 풀어내는 것
* Syntactic Parse tree
 * 그 문법 관계 구조를 Tree형태로 나타낸 것
* 의미 분석의 진입경로 
 * 많은 NLP 문제, 응용에 사용됨
 * 기계번역, 요약, 질의응답(QA), ..
 * NLP 코어 기술 중 하나
* Types
 * Consituency Parsing
 * Dependency Parsing

![images](https://lee6boy.files.wordpress.com/2013/06/parsing-dependency-parsing-graph-based-parsingec9db4-ebad94eab080-002.png)

# Consituency & Dependency
## Constituency
* 구성, 구조
* 단일 단위를 갖는 단어의 그룹 : 구(Phrases)

> 예) John loves Mary <br/>
> 동사 loves와  명사 Mary는 동사구(Verb phrase)를 구성한다.<br/>
> 명사 John과 동사구 "loves Mary"는 문장을 구성한다.

* 영어와 같이 어순이 비교적 고정적인 언어에 맞음
* 구구조문법을 통해 문장을 분석해나감
 
## Dependency
* 의존

> 예) John loves Mary<br/>
> "john"은 동사 loves의 주어이다.
> "mary"는 동사 loves의 직접목적어이다.

* 어순이 복잡한 언어에 알맞음 : scrambling language
* 한국어 같은 자유 어순을 가지거나 문장성분이 생략이 가능한 언어에서 선호됨

# Constituency Parsing
## Evidences
* Subsittution 
* Construction
* Ordering
* Relocations

## Context-Free Grammars(CFG)
* Phrase-Structure Grammar(구구조문법)
* Backus-Naur Form(BNF) (BN기법)
* production 규칙 집합의 구성
 * NP -> Det Nominal
 * NP -> ProperNoun
 * Nominal -> Noun|Nominal Noun
 * Det -> a | an | the
 * ProperNoun -> I|you|he|she|it|they|...
 * Noun -> abandon|abduction|...|zoo
* "a zoo" 
 * NP 
 * -> Det Nominal
 * -> Det Noun
 * -> a zoo

## CFG Formal Definiton
* 4가지 인자
 * N : non-terminal symbols (비종단기호)
 * => e.g. NP, VP, PP, AP, Noun, Verb, Adj, Det
 * SIGMA : terminal symbols (종단 기호) 
 * => e.g., a , the, flight, book, that, I, my ...
 * R : production rules(생성규칙) : A->B
 * -> A (mother) : non-terminal symbol
 * -> B( (daughters) : terminal/non-terminal bolsyols
 * => e.g., S -> VP, S -> NP VP, S -> Wh-NP Aux NP VP, NP -> NP PP
 * S : start symbol(초기기호, 개시기호)
 * =. e.g., S

### example of CFG grammar

```
• S → NP VP
• S → VP NP
• VP → Verb
• VP → Verb NP
• VP → VP PP
• NP → Noun
• NP → Det NP
• NP → Noun NP
• NP → NP PP
• PP → Prep NP
• Noun → time
• Noun → flies
• Noun → arrow
• Verb → time
• Verb → flies
• Verb → like
• Verb → arrow
• Prep → like
• Det → an
```

# Dependency Parsing
* 단어와 단어간의 관계를 기본으로 누가 그 단어의 헤드인지 차일드인지-의미적으로 지배하는지 지배당한지(지배소, 피지배소)의 관계를 구분하는 방법
## Transition-based / Graph-based
* transition-based
 * 두개의 대상단어의 의존여부를 결정하고, 이를 이용하여 의존트리를 점차적으로 완성해나가는 방법
 * 지역적 방법
 * SVM을 이용한 Shift-Reduce 방식 알고리즘
* Graph-based
 * 가능한 단어의 쌍의 의존가능성을 여러문맥자질로 표현하고, 이를 점수화함으로써 가장 점수가 큰 의존트리를 찾는 방법
 * 전역적 방법
 * CoNLL-X에서 1위

# refs.
* https://lee6boy.wordpress.com/2013/06/28/parsing-dependency-parsing-graph-based-parsing%EC%9D%B4-%EB%AD%94%EA%B0%80/
* https://en.wikipedia.org/wiki/Parse_tree
* http://www.chokkan.org/lectures/2012nlp/04.pdf
* http://www.chokkan.org/lectures/2012nlp/05.pdf