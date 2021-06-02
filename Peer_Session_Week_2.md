## Day06⛈

2021.05.31(월)

### 대회토크

#### 1️⃣DKT 2주차 마일스톤 정하기

- Baseline 통일 (이번주 말까지..?)
- 논문 리뷰
- 각자 생성한 feature 공유 및 리뷰
  - 목 : 종헌/태양/수지
  - 금 : 현규/재희/익효

- ((가능하다면)) 피어시간 전에 금일 실시 사항을 정리하고,..(네 저도 어려워요..) 나눌 논의가 있다면 사전에 정리해야 피어세션을 더 잘 활용할 수 있을 것 같아요.(권-고 사항)
- 의견)) 팀이쿄 DKT Core Time 정하면 어떨까요? 
  - 각자 여러 준비를 병행하고 있어서 DKT에 집중이 잘 안되는데(네 저요..) **(네 저도요....)**
  - 리더보드.. 신경을 안쓴다고 해도.. 아무래도 팀의 사기? 의지?와 유관한 것 같기는 해요..ㅎ
  - 우리끼리 코어 타임을 정하고 그 시간만이라도 집중하면 어떨까요?
  - ex) 매일 14시~피어세션까지! 최소기준으로 잡되, 각자의 공식 일정에 따라 유동적으로 운영하고,,되도록 지키기..?!

#### 2️⃣익일(6/1) 멘토링 계획(질문 정리)

#### 3️⃣네트워킹 데이 참여 신청 논의

#### 4️⃣ 파생변수에 대한 논의



------

## Day07🤐

2021.06.01(화)

### 멘토링(with 서중원 멘토님)

😎 **멘토님의 공유 자료 :** [멘토링_week01_dkt.pdf](..\..\..\..\Downloads\멘토링_week01_dkt.pdf) 

- **대회 관련 질문**(Can't Tell이 대부분..😥)

  - LGBM을 진행하고 있는데 feature는 많으면 많을수록 좋은건지?

  - feature importance를 확인했을 때 중요도가 낮은 feature에 대해서는 삭제해도 되는지?

  - 추가로 오버피팅이 자주 발생하는데 변경해볼만한 parameter가 어떤게 있을지..
  - 사용중인 parameter는 다음과 같습니다.(사진 첨부)
  - 파생변수와 관련된 제 Logic을 검토해주실 수 있을까요? [링크](https://www.notion.so/P4-Sunday-31-May-21-05-31-2bc8277921ce47fea82c4c3a9b84dac5)
  - 파생변수를 만들 때, 변수간의 자기 상관성 등은 고려하지 않아도 될까요?
  - args.total_steps = int(len(train_loader.dataset) / args.batch_size) * (args.n_epochs) 이 부분이 args.total_steps = int(math.ceil(len(train_loader.dataset) / args.batch_size)) * (args.n_epochs)이 되어야 하지 않을까요?

- **대회 무관 질문**

  - 개발자의 CV 작성 방법에 대한 팁을 주시면 감사하겠습니다!!
    - 보내주시면 봐드리겠습니다!!
  - 개발자의 영어 공부...는 다른가요?
    - 다르지 않습니다!!! PPT => 블로그 포스팅 => 논문 순으로 **"쓰는"** 연습을 하세요!

### 대회 토크

#### 우리끼리 질문&답변

- Logit의 확률이 극단적일수록 AUC가 올라가는거 맞죠?
- 그러면, TanH처럼 더 극단적인 Activation Fuction을 써보는건 어떄요?

#### Daily Plan

| 이름 | 내용                                                         |
| ---- | ------------------------------------------------------------ |
| 현규 | 1. 이전 강의 수강 및 학습정리<br />2. Data 늘려서 학습 실험하기<br /> 3. Sequence 길이 늘려보기 (50으로 늘렸을 떄 성능 up) <br />4. epoch 늘려보기 (50으로 늘리고, early stop걺.) <br />5. Hidden Size 변경해보기 |
| 종헌 | 1. feature engineering 남은 거 다 하기 <br />2. transformer model 만들기 |
| 재희 | 1. [데일리미션]( https://colab.research.google.com/drive/1x4w3e5PcTlLRkB99WfOGwtpec7PjvuWi?usp=sharing) <br />2. grid search ⇒ random search ⇒ Bayesian search <br />3. Permutation feature importance <br />: feature 별 중요도를 알기 위해, feature 하나씩 shuffle 해서 모델의 에러를 구해보는 방법 <br />⇒ 많이 쓰이고 성능이 좋은 방법이라고 함<br />(서중원 멘토님이 멘토링 때 언급했으며, 허태명 마스터님도 feature selection 할 때 <br />이 방법을 활용하신다고. sklearn에 구현되어 있음)<br />4. optuna.. <br />5. 정형 강의 완강<br />6. Tabular Data Masking (feat, TabNET) |
| 태양 | 1. feature selection <br />2. One hot encoding <br />3. parameter 조정 <br />4. 면접 준비 |
| 익효 | 1. time differ 삭제 <br />2. 카테고리별 user count 추가 <br />3.  면접 준비 |
| 수지 | \- 궁금증 해결하기 <br />1. elapsed가 0인 것 중에 규칙이 있을까? ⇒ 특정 태그/시험지/문제에서 많이 발생했다던지 <br />2. 문제 풀이 시간 같이 더 중요하게 느껴지는 feature에 scaling한 후 * 2 하는 식으로 곱해주면 중요도를 주는 효과가 있을까? <br />3. '문제의 난이도' feature를 종합 선물 세트처럼 만들어보면 어떨까 <br />⇒ 문제의 정답률, 문제가 속한 시험지의 정답률, 문제 태그의 정답률에 가중치를 줘서 하나로! <br />4. 40분 걸리는 elapsed 코드의 시간을 줄이는 방법?! → 이거 2강_EDA Code에 있는거 쓰면 금방 되던데요? |

------

## Day08📜

2021.06.02(수)

### 대회 토크

- 재희 : 정형 데이터 강의를 중간부터 다 들음. lgbm말고 catboost도 좋은 듯. 
  - 김기민님 솔루션 보니까 마케팅쪽으로 접근했다고 함. 눈에 띄었던 게 '코호트분석'
    - min_time으로 정렬해서 성능이 올랐던 수지님 경험은 이와 유사하게, "유입된 시점에 따라서 동일한 경험을 공유할 것이다라는 가설"이 맞았던 것 같다. 코호트 분석을 하면, 이런 유입 시점으로 그루핑해서 사용한다. 쇼핑몰 마케팅에 지금도 많이 사용되고 있는 기술이라고. 
    - 시간대에 따라 점수가 다른가?와 같은 정보를 추가할 수 있지 않을까? 
  - 카디널리티가 높은 문제는 여러 해결 방법이 있더라. 범주형 변수 인코딩 방법들. 특히 너무 변수가 많은 경우 합칠 수 있는 Category는 합쳐서 사용하더라 
  - permutation Feature의 Importance : Feature들을 무작위로 셔플해서 Error를 확인하는 개념임. Error가 커지는 Feature == 중요한 Feature 
    - 일반적으로 많이 쓰는 좋은 방법이라더라. 
    - 모델을 학습할 때 importance를 측정하는 것이 아니라서, 태양님이 활용했던 그냥 feature importance와는 방법이 조금 다름. 
    - Permutation Feature Importance로 검색해보면 자료 금방 나옴.
  - 다양한 Feature Selection의 다양한 방법이 있음. notion에 올려놨어요. 
  - 모델을 학습시킬 때부터 쓸 수 있는 것과, 아닌 것으로 나눌 수 있음. 

- Cardinality (집합의 크기)
  - 낮다 → 성별(남, 여)
  - 높다 → 날짜(1~31일)

- 수지 : 퀸수지님 : Last Query Transformer [🤔요상한 Last Query Transformer의 세계](https://www.notion.so/Last-Query-Transformer-4f0e0efa35404839aa39a2b7615cda12) 브리핑
  - 결론 : 우리 데이터셋에 맞는 모델인지 잘 모르겠다.
- 태양 : test data 마지막 문제들 빼고 데이터로 활용..을 안해서 리더보드 성능이 안나오나보다..!
- 현규 : cardinality가 높은 assessmentID같은 feature를 빼보는 아이디어
  - 재희 : 인간지능보다는 .. 이미 구현되어 있는 Feature Selection 방법을 활용하는게 좋을 것 같아요.

#### Daily Plan

| 이름 | 내용                                                         |
| ---- | ------------------------------------------------------------ |
| 현규 | 1. 밀린 강의 & 학습정리 (꼭 하겠음.) <br />2. Data 늘리기 1 (사용자의 이전 Interaction으로 Data 만들기) <br />3. Data 늘리기 2 (Test Set에 있는 Interaction으로 Data 만들기) <br />4. Data양에 비해 Value가 많은 (ex. ItemID) Categorical Feature 제거해보기 <br />5. Scheduler, Optimizer 등 기본 Option 변경하기 (Cos, Adamp 등) |
| 종헌 | 1. validation 부분, model 구조 다시 생각하고 만들어보기 <br />2. feature 만드는 부분 pandas로 다시 고치고 github 업로드 하기 <br />3. CV 만들기 |
| 재희 | 1. [데일리미션]( https://colab.research.google.com/drive/1x4w3e5PcTlLRkB99WfOGwtpec7PjvuWi?usp=sharing) <br />2. grid search ⇒ random search ⇒ Bayesian search <br />3. optuna.. <br />4. Tabular Data Masking (feat, TabNET) |
| 태양 | 0. 카카오 면접(너무 홀가분)<br />1. 생각했던 parameter 조합으로 제출<br />2. 밀린 강의 듣기... <br />3. baseline LSTM 이해하기 <br />4. 데일리 미션 하나씩 공부하기 |
| 익효 | 0. 카카오 면접(너무 홀가분)<br />1. 모델 공부 <br />2. 코딩 테스트 |
| 수지 | - 알짜배기 feature들로 last query transformer 돌려보고 그래도 성능 낮으면 쿨하게 폐기 <br />- 음 saint...???? 오늘 수요일이라 못 할 것 같긴 하당 |