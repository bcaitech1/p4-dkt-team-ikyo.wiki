## Day01⏰

2021.05.24(월)

### 대회토크

- 정형 데이터와 비슷할 것 같다! 전통적인 ML 방법들의 좋은 성능이 예상된다
- 팀내 자연어 위주의 경험들이 많아서 걱정

#### Upstage DKT solution 발표 영상

- 박현병 멘토님의 1등 솔루션 발표
  - https://youtu.be/Z2Vm62QXR_Y?t=485
- 데이터가 많지 않아서 **GRU** 사용, 우리 대회에서는 확인 필요
- 최근 50개 문제에 대해서만 Feature로 사용
- 데이터 개형 자체도 다름 => 우리 대회 EDA가 많이 필요할 듯
- 서일 캠퍼님의 [토론게시판 글](http://boostcamp.stages.ai/competitions/42/discussion/post/340) 참고하면 좋을듯

#### 태양님의 To-do list

-> [discussion tab](https://github.com/bcaitech1/p4-dkt-team-ikyo/discussions/2)으로 이사!

1. 문제에 대한 정답 비율 feature 추가
2. KnowledgeTag별 정답 비율
3. 사용자에 대한 정답 비율 feature 추가
4. 사용자별 KnowledgeTag 정답 비율 중앙값은 필요할까?
5. softmax가 좋을까?
6. 문제 푼 시간 추가 ex) 600초가 넘어갈 경우 하나의 값으로 대체
7. testId 앞의 3자리 중 가운데 자리만 1~9 값을 가지고 feature로 사용 가능
8. feature가 많아지면 PCA 진행 후 분류
9. 문제 임베딩을 Graph를 사용해서 해볼 수 있지 않을까?

#### feature PCA가 필요할까?

- 데이터를 설명하는 분산을 확인해보면, 10~20%가 거의 모든 데이터를 설명해서 쓰는 것임
- 원 핫 인코딩을 하게 되면, 각 ID별로 Feature가 생기기 때문에 차원을 줄이는 게 좋겠다는 생각
- 다만 최근 알고리즘들은 차원 축소를 하지 않고도 좋은 성능을 보이는 것들이 있어서, PCA를 무조건 해야하는 것은 아닐 수 있음

#### 금주의 Milestone

1. 각자 EDA 후 인사이트 공유하기
2. 최대한 다양하게 Feature Extraction & Engineering
3. Baseline code와 친해지기

------

## Day02👨🏻‍🏫

2021.05.25(화)

### 멘토링(with 서중원 멘토님)

#### 도와 주실 수 있는 부분 1

- 깃헙 협업
- 실험관리 세팅
- 리눅스/파이선/파이토치 관련
- 그 외 다양한 프로젝트 아이디어

#### 도와 주실 수 있는 부분 2

- 취업이나 창업 관련
- 해외 유학이나 취업 관련
- 개발자 영어 학습법
- 직장 없이 커리어 개발하는 방법

#### 도와 주실 수 있는 부분 3

- 인간적인 부분 관련 (심심할때, 불안할 때, 자랑하고 싶을 때)
- 개인적인 어려움이 있을 때
- 홍대에서 놀고 싶을 때 (2번 출구 패스트 파이브 건물에 계시다고 함.)

#### 멘토링 타임 스케줄

- 매주 화요일 (마지막 주에는 멘토링 없음.)
- 블로그 운영방법, Elastic Search Engin 만들기, Github 협업하기.
- 다음 주에는 Github에 대해서 얘기 나눠볼 예정임.

#### 대회 관련 조언

- 가장 중요한건, 여태 해봤던 것을 얼마나 적용하냐가 중점일 것 같다.
- 그래서, 최종적으로는 아주 소수점으로 등수가 나눠질 것 같다.
- Baseline Code : 멘토님이 짜신게 맞음. gather_index 무시해도 됨. pre-padding으로 바꾸면서 필요 없어짐. interaction은 값에 1을 더해주는 것임(?).
- Loss & Train : 모든 Token에서 Loss를 발생시키면, 성능이 나빠졌었다.
- Baseline Code : max_seq_length보다 적게 문제를 푼 학생은, 패딩이 앞쪽에 붙어서 가장 마지막 Token의 결과를 보면 되는게 맞음. 1씩 더해져서, 틀린 것은 1, 맞은 것은 2로 라벨링 됨.
- ML : 유저와 문제에 대해 Label Encoding을 했음. (One Hot과 큰 차이가 없었음.) 태양님 질문(?)에 대해서 즉답은 어려웠다.
- 이전 Competition : Feature가 2개밖에 없고, 데이터가 적었던 게 맞다.
- Feature Engineering : 현재는 카테고리컬한 Feature만 있는데, 뉴메릭한 Feature에 대한 임베딩은 공유해주실 예정임. 강의에서도 제공해줄 예정임.

#### 기타 질문

- ODQA Repo : 깃헙 꾸밀때 참고하는 Link (https://github.com/mindslab-ai/voicefilter), 깃헙에 용량 문제로 데이터를 못올리는 경우에는 Google Drive 링크를 남기는 듯함. 사용을 할 수 없는 형태로 공유하면, 아무도 안볼듯! 결과적으로는 독자를 위한 Repo를 만드는게 좋을 것 같다.

### 대회 토크

- 재희 : 제출 중 최고 성능 낸 파라미터 공유
  - max_seq_length : 25
  - hidden_dim : 256 
  - n_layers : 3 
  - lr : 0.00005 
  - optimizer : adamp
- 현규
  - baseline 공부
- 종헌
  - baseline 공부
  - casual convolution model 구현, 실험
- 태양
  - baseline 실행 
  - parameter 변경  
    - split data 0.9 일때 0.7252

- 익효
  - add feature 수정 
  - 추가된 feature를 이용하여 학습(bert)

- 수지
  - useful settings 게시판 정리
  - dkt 게시판 정리 + PCA 공부
  - 익효님 add_features.ipynb 공부
#### 제출횟수 나눠 가지기!

- (어느 정도의 성능이 나올때까지) 인당 1개를 나눠가지되, 나머지 4개는 그날 그날 분배!
- 오늘 : 종헌 4 / 익효 3 / 재희 1 / 수지 1 / 선착순 1
- 선착순 쿼터는 새벽에 '나다!' 싶은 사람이 제출하기로.
- 매일 제출 횟수 10번 채우는 것이 목표! 🤴
------
