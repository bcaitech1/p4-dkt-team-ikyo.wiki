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

1. 문제에 대한 정답 비율 feature 추가
2. KnowledgeTag별 정답 비율
3. 사용자에 대한 정답 비율 feature 추가 /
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