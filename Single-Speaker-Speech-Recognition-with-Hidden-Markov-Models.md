# Single Speaker Speech Recognition with Hidden Markov Models
* 은닉마르코프모델(HMMs)을 이용한 단일화자 음식인식
* [Source Page](https://kastnerkyle.github.io/blog/2014/05/22/single-speaker-speech-recognition/?utm_content=buffer14948&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
* HMMs는 시간적인 흐름과 연관된 데이터를 표현하고 분류하는데 강력하고 유연한 방법이다. 그리고 수년간 음성인식시스템에서 주요 구성요소였다.
* 나는 단순한 음성인식시스템의 좋은 예제(코드와 함께)를 아주 어렵게 찾아내였다. 그래서 나는 이 포스트를 작성하기로 결심했다. 비록 이 구현은 "최고 음성인식기"를 이기지는 못하지만, 어떻게 HMMs가 음성인식과 다른 분야에 이용될수 있는지에 대한 인사이틑 제공하는데 의의를 두고 싶다.
* 이 포스트안에서는, HMMs가 무엇인지를 정의할 것이다. 그리고 그것인 한가지 형태(Gaussian Mixture Model HMM, GMM-HMM)를 numpy+scipy를 이용하여 어떻게 구현하는지를 설명할 것이다. "제품 수준"의 HMM 구현을 위해서는, [hmmlean](https://github.com/hmmlearn/hmmlearn)을 참고라하. 그것은 [sklearn](http://scikit-learn.org/stable/)의 한 부부ㄴ으로 구현된 HMM을 가지고 있다.

## 데이터
* 이 알고리즘을 데모하기위해서는 동작을 위한 데이터 셋이 필요하다. 나는 [<google code project by Hakon Sandsmark>](https://code.google.com/p/hmm-speech-recognition/downloads/list)의 샘플 데이터셋을 사용하기로 정했다. Guassian Mixture Model HMM(GMM-HMM)을 구현할때도 이 코드를 레퍼런스로 사용했다. 이것들은 내 구현을 테스팅하여 레펀런스 프레임 정도의 성능을 내는데 도움을 주었다.
* 다른 사용가능한 데이터셋은 좀 더 크고 다중화자(multispeaker)용이다. 그러나 그 단순한 최대 주파수 피처도 이 예제에서는 다중화자 상태에서 잘 동작하지 않았다. (같은 단어에 대해서 화자에 따라 다른 주파수 대역(content)을 가지고 있다. 남자/여자의 경우에도..) 차기 작업에서는 좀더 진보된(발전된) 자질 추출 기술(feature extraction techniques)을 오디오에 대해서 커버할 예정이다. 그리고 다중 화자 인식을 위해 이러한 예제들로 확장할 예정이다.
```python
%matplotlib inline
from utils import progress_bar_downloader
import os
""" Hosting files on my dropbox since downloading from google code is painful
Original project hosting is here: https://code.google.com/p/hmm-speech-recognition/downloads/list
 Audio is included in the zip file  """
link = 'https://dl.dropboxusercontent.com/u/15378192/audio.tar.gz'
dlname = 'audio.tar.gz'

if not os.path.exists('./%s'%dlname):
    progress_bar_downloader(link, dlname)
    os.system('tar xzf %s'%dlname)
else:
    print '%s already downloaded!'%dlname
```
* or 
```python
wget https://dl.dropboxusercontent.com/u/15378192/audio.tar.gz
tar -xzvf audio.tar.gz
```
* 내려받은 화일에서의 음성 데이터 확인
```python
import os
fpaths = []
labels = []
spoken = []
for f in os.listdir('audio'):
    for w in os.listdir('audio/' + f):
        fpaths.append('audio/' + f + '/' + w)
        labels.append(f)
        if f not in spoken:
            spoken.append(f)
print 'Words spoken:',spoken
```
* Output
```python
Words spoken: ['kiwi', 'apple', 'banana', 'orange', 'pineapple', 'peach', 'lime']
```
* 이 데이터는 전체 7개 단어에 대한 음성데이터들이 들어 있으며, 각 단어별 15개 다른 음성데이터들로 이루어져있다. 전체 105개 파일이다. 다음으로 파일들로부터 싱글 데이터 행렬(zero padding files to uniform length)을 추출하고, 각 데이터들에 대한 올바른 라벨을 갖는 라벨 벡터를 만들것이다.
 * label vector
```python
#Files can be heard in Linux using the following commands from the command line
#cat kiwi07.wav | aplay -f S16_LE -t wav -r 8000
#Files are signed 16 bit raw, sample rate 8000
from scipy.io import wavfile
import numpy as np

data = np.zeros((len(fpaths), 32000))
maxsize = -1
for n,file in enumerate(fpaths):
    _, d = wavfile.read(file)
    data[n, :d.shape[0]] = d
    if d.shape[0] > maxsize:
        maxsize = d.shape[0]
data = data[:, :maxsize]

#Each sample file is one row in data, and has one entry in labels
print 'Number of files total:',data.shape[0]
all_labels = np.zeros(data.shape[0])
for n, l in enumerate(set(labels)):
    all_labels[np.array([i for i, _ in enumerate(labels) if _ == l])] = n
    
print 'Labels and label indices',all_labels
```
* output
```python
Number of files total: 105
Labels and label indices [ 0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  0.  1.  1.  1.
  1.  1.  1.  1.  1.  1.  1.  1.  1.  1.  1.  1.  5.  5.  5.  5.  5.  5.
  5.  5.  5.  5.  5.  5.  5.  5.  5.  4.  4.  4.  4.  4.  4.  4.  4.  4.
  4.  4.  4.  4.  4.  4.  3.  3.  3.  3.  3.  3.  3.  3.  3.  3.  3.  3.
  3.  3.  3.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.  2.
  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.  6.]
```
## Science Fiction(Double Feature)


