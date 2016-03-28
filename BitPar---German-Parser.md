# bitpar

* Helmut Schmid developed BitPar, a parser for highly ambiguous probabilistic context-free grammars (such as treebank grammars).
* BitPar uses bit-vector operations to speed up the basic parsing operations by parallelization. 
* It is implemented in C and distributed as compiled code.
* http://www.cis.uni-muenchen.de/~schmid/tools/BitPar/
* 
## install

* bitpar 

```
 mkdir /your/installation/dir
 cd /your/installation/dir
 wget ftp://ftp.ims.uni-stuttgart.de/pub/corpora/BitPar/BitPar.tar.gz
 tar xzf BitPar.tar.gz 
 cd BitPar/src
 make
 cd ../..
```

* ubuntu error

> `bitopt.h`에  `#include <stddef.h>`추가

* install german model

```
 wget ftp://ftp.ims.uni-stuttgart.de/pub/corpora/BitPar/GermanParser.tar.gz
 tar xzf GermanParser.tar.gz
 cd GermanParser/src
 make
 cd ../
 cp ./src/tmod ./bin/
 cp ../BitPar/src/bitpar ./bin/
```

* test

```
$ cd GermanParser
$ cat > sample.de
Gott über alles lieben.
$  ./parse.sh < sample.de
reading the grammar...finished
reading the lexicon...finished
reading the word class guesser...Lexicon contains no words from word class 131!
finished
parameter estimation...finished
1
raw cpu time 0.050
finished
1
(TOP
  (S-TOP
    (PN-SB
      (NE-PNC-Nom.Sg.Masc Gott)
      (NE-PNC-Nom.Sg.Masc über))
    (VP-OC
      (PIS-OA-Acc.Sg.Neut alles)
      (VVINF-HD-Inf lieben)))
  (\$. .))
 finished
$ $ ./parse_oneline.sh < sample.de
reading the grammar...finished
reading the lexicon...finished
reading the word class guesser...Lexicon contains no words from word class 131!
finished
parameter estimation...finished
1(TOP (S-TOP (PN-SB (NE-PNC-Nom.Sg.Masc Gott)(NE-PNC-Nom.Sg.Masc über))(VP-OC (PIS-OA-Acc.Sg.Neut alles)(VVINF-HD-Inf lieben)))(\$. .))

raw cpu time 0.040
finished

```