(~1/7)

## 1. 유튜브 자동 자막 생성 & 스크립트 다운로드 서비스
유튜브에서는 영상 제작자가 따로 자막/스크립트를 올리지 않아도 구글 번역을 통해 자동 생성된 자막을 이용할 수 있다. 그러나 그 품질이 별로 좋지 않고, 한국어의 경우에는 자막을 켜는 것이 오히려 영상 시청에 방해가 될 정도이다. 

그러나 영상의 소리를 켜지 못하는, 또는 듣지 못하는 여러 상황들이 존재하기 때문에 (개인적으로) 장기적으로 봤을 때 모든 영상에 적절한 자막이 들어가야?한다고 생각한다. 언어의 경우는 지역적인 ~~~ 네이버의 Clova Speech Recognition(CSR) api이 한국어에 대해서~ 좋을것같다~ 

[이런 기사](http://koreabizwire.com/naver-ahead-in-ai-recognition-technology-battle/115662)에 따르면, 한국어 인식에 있어서는 네이버가 구글이나 애플을 앞서는 실력을 가지고 있다고 한다. 

#### 조사가 더 필요한 부분
* CSR의 성능이 정말 구글 api보다 유의미하게 뛰어난가?
  * 일단 참가 신청을 해서 크레딧을 얻은 다음 비교해 봐야 할 듯
  * 또는 비교한 자료가 있으려나
* 영상의 음성을 어떻게 추출할 것인가?
* CSR의 음성 인식 가능 시간은 최대 60초다. 1분 이상의 영상에 대해 어떻게 처리를 해 줘야 하는가? 또는 처리가 불가능한가?
* 저작권 문제

## 2. 영상 요약 서비스
영상에서 나타나는 사물, 사람들의 표정과 동작 등을 분석해 '상황'을 추출해 주는 서비스

#### 기술

* 사용할 api
  * Pose Estimation
  * Object Detection
  * Clova Face Recognition (CFR)
* 영상에서 일부 프레임을 추출해서 분석하는 방식 (이런 논문 있었던 것 같기도)

#### 비슷한 서비스
* [Google Cloud Video Intelligence](https://cloud.google.com/video-intelligence/): 사실 바로 앞에서 말한 모든 것들을 실제로 구현하고 있는 서비스..ㅠㅠ 이런 걸 우리가 다시 바닥부터 구현한다면 좋은 경험은 되겠지만 차별점을 찾지 못한다면 공모전에 내기는 어려울 듯함. 

## 3. 근육을 쓰기 힘든 사람들을 돕는 서비스
a. 의사소통을 도와 줄 수 있는 서비스
* 안면 근육을 움직이기 힘든 사람의 미세한 표정 변화를 분석하는
b. 병의 진단 또는 진행 상태를 측정하기 위한 서비스
* 움직임의 변화, 자세 등

#### 기술
* 사용할 api
  * Clova Face Recognition (CFR)
  * Pose Estimation

#### 조사가 더 필요한 부분
* 우리가 이용할 수 있는 api를 생각했을 때, 어떤 측면에 집중하는 것이 좋을까?

#### 레퍼런스 (추가해 주세요)
* [안구 마우스](https://news.joins.com/article/7454356)
* [S-vital](https://platum.kr/archives/86609)
* [AAC 소개](http://www.myaac.co.kr/web/introduce/about2)

## 4. 무보 생성 서비스
무보는 춤을 기록하는 악보라고 할 수 있다. 무보에 춤을 기록하는 방법을 무용기록법dance notation이라고 하는데, 그 종류에는 [Labanotation](https://en.wikipedia.org/wiki/Labanotation), [Benesh Movement Notation(BMN)](https://en.wikipedia.org/wiki/Benesh_Movement_Notation) 등이 있다. 

그러나 현재까지 이러한 기록법은 대부분 사람의 눈과 손에만 의존하는 것으로 보이며, 고전 무용이 아닌 경우 이를 기록할 수 있는 기록법이 부재할 뿐만 아니라 ~~

그래서 AI를 통해 춤 동작을 손쉽게 포착하고 무보로 기록하는 서비스가 있으면 어떨까 생각해 보았다. 춤 관련 데이터베이스들을 살펴 보면

어쩌면 문자가 등장하고 ~~가 등장하는 동안에도 춤은 여전히 구전의 영역에 속해 있었던 것일 수도... 영상도 있지만... 영상과의 차별점은 무엇일까?

#### 비슷한 서비스
* [GenLaban](https://www.semanticscholar.org/paper/GenLaban%3A-A-tool-for-generating-Labanotation-from-Choensawat-Nakamura/54e5d5e2778ff1b911461c387d64a3e628802e36): 모션 캡처를 통해 라반 기록법(라바노테이션)에 따른 무보를 생성해 주는 툴. 

=> 정확도는 상대적으로 높겠지만 일반인이 쉽게 쓰기에는 무리가 있다. 우리는 정확도는 조금 떨어지더라도 좀 더 쉽게 사용할 수 있는 보편적인 툴을 개발할 것! 

#### 기술
* 사용할 api
  * Pose Estimation
  * (Object Detection?)
    * 도구가 필요한 춤의 경우. 그러나 이에 대한 기록법이 존재하는지에 대한 조사, 그리고 우리가 공모전에 제출할 때 그런 춤까지 고려할지에 대한 합의 필요
* 웹? 앱?

#### 조사가 더 필요한 부분
* 무용기록법 자체에 대한 이해 
* 무보 이외에 현재 춤을 기록하는 방식에는 어떤 것들이 있는지 (그림, 영상 등)
  * 그리고 그것들은 어떤 과정 또는 기준을 통해 기록되는지
* Pose Estimation의 사용과 관련된 예시들, 논문들

#### 그 밖의 레퍼런스
* [Dance Databases (University of Matyland)](https://lib.guides.umd.edu/c.php?g=326426&p=2192763)
* [Scottish Country Dance Databases](https://my.strathspey.org/dd/index/)
* [Kinégraphe: 어반 댄스를 위한 무용기록법](https://etapes.com/kinegraphe-un-systeme-de-notation-pour-la-danse-urbaine/)

---------------------

[NAVER AI Burning Day 공식 웹사이트](https://campaign.naver.com/aihackathon_ai_burning/)

[네이버 클라우드 플랫폼 AI Service 목록](https://www.ncloud.com/product/aiService)



