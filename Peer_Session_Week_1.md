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

| 현규 | 종헌                                                   | 재희                                                         | 태양                                                         | 익효                                                        | 수지                                                         |
| ------------- | ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------ |
| baseline 공부 | baseline 공부<br />casual convolution model 구현, 실험 | max_seq_length : 25 <br />hidden_dim : 256  <br />n_layers : 3  <br />lr : 0.00005  <br />optimizer : adamp | baseline 실행 <br />parameter 변경  <br />split data 0.9 일때 0.7252 | add feature 수정 <br />추가된 feature를 이용하여 학습(bert) | useful settings 게시판 정리<br />dkt 게시판 정리 + PCA 공부<br />익효님 add_features.ipynb 공부 |


#### 제출횟수 나눠 가지기!

- (어느 정도의 성능이 나올때까지) 인당 1개를 나눠가지되, 나머지 4개는 그날 그날 분배!
- 오늘 : 종헌 4 / 익효 3 / 재희 1 / 수지 1 / 선착순 1
- 선착순 쿼터는 새벽에 '나다!' 싶은 사람이 제출하기로.
- 매일 제출 횟수 10번 채우는 것이 목표! 🤴
------
## Day03😫

2021.05.26(수)

### 대회 토크

- 익효 : CV와 리더보드 성능이 너무 다르다. 오버피팅의 문제인지, Validation의 문제인지, Testset의 평가에 문제가 있는지 모르겠다. 어디에 문제가 생기고 있는지 모르겠음. 혹시 BERT baseline 제출해보신 분 있는지?

  - 재희 : BERT Baseline으로 돌려보니까 Validation 상으로 성능이 매우 떨어짐. 근데, 제출을 해본건 ryu_baseline뿐임. 그래서 validation과 Test의 경향이 같은지는 모르겠다.
  - 종헌 :  Validation에서 성능이 떨어져서 제출안해봤고, Validation에서 성능이 올라가서 제출해봤는데 LB상에서는 떨어지는 경험이 있었음. Validation이 어떻게 구성되는지, 먼저 알아야 분석이 가능할 것 같다.
  - 익효 : 단순히 Val과 Test의 어느정도 차이가 있고, 왜 있는지가 궁금함.
  - 재희 : 지금 팀 전체가 어느정도의 경향성을 보이는지 알 수 없으니, 태깅해주면 좋을 듯.
  - 태양 : Train과 Val의 차이는 많이 줄였다. Val에서는 80을 넘겼음. lgbm쓸 때는 seed를 안에 넣어줘야 함.

- 태양 : feature와 overfitting에 대한 해결책을 좀 찾은 것 같다.

  - 저랑 익효님과는 방향이 다를 수 밖에 없다. 왜냐하면 lightbgm이 애초에 overfitting이 쉽게 된다고 한다. lightbgm이 depth를 줄여보고 leaf도 줄여보고 파라미터의 수를 줄이니까 재희님 baseline보다는 좀 더 높게 나왔다.

  - Test시에 성능이 떨어지는게, 그때 Feature만드는게 이상해서일까? 라는 생각이 듬.

- 익효 : 비슷한 생각으로 해봤는데 acc는 올랐는데, AUC는 그대로였다.

- 재희 : CV와 LB의 성능 measure 방법이 동일하도록 setting을 해야 한다고 마스터님께서 항상 강조하시던 부분이다.

  → 이영수 마스터님이 자주 강조하시는 내용임. Validation과 Test의 경향을 같도록 하자.

  → 수지님이 캐글에 있는 글 링크 알려줌. 검증 전략 관련된 내용임.

  링크 : https://www.kaggle.com/its7171/cv-strategy

- 태양 & 종헌 : AUC Loss를 쓰자. lgbm에는 있음. 구현은 하고 있는데, 어렵다. lgbm metric 링크 줌.

  [microsoft/LightGBM](https://github.com/microsoft/LightGBM/blob/master/src/metric/metric.cpp)

- 종헌 & 익효 & 재희 : Test의 매트릭이 동일하지 않을 수도 있고, Loss를 어떻게 할까, val 전략을 어떻게 할까.

- 현규 : 일단 익효님 feature를 추가한 경우에만 문제가 생기는 지에 대해서는 feature를 만드는 과정에서 마지막 시점의 target이 되는 부분을 포함하게 되면 그런 문제가 생길 수도 있을 것 같다.

  → 정리하자면 test에서 만들 수 없는 feature를 train이나 validation에서도 만들면 안된다.

  → validation이 오르는데 test가 떨어지는 경우는 data가 leaking되는 경우 인 것 같다.

#### 빛현규의 피어세션 총망라

1. Feature를 만들 때, Train과 Valdation에서만 만들 수 있는 정보라면, Test에서 제대로 작동하지 않는게 맞는 것 같다. 
   → Test에서 만들 수 있는 Feature만을 생성해서 사용해야 할 듯.
2. val이 오르는데 test가 떨어지는 경우는 data licking 등의 문제가 있던 느낌.. so, 어떻게 나누는지 보고, 바꿔야할 것 같음.
3. Test에서 메저를 어떻게 하는지 알아보는 것도 좋은듯. (근데 어떻게..?)
4. 매트릭 자체에 대한 이해도 필요할 듯. **what is auroc?**
5. loss를 해당 매트릭에 맞게 쓰는 건 좋은 듯.

**+) [조민정님의 AUC 설명](http://boostcamp.stages.ai/competitions/3/discussion/post/145) 굳**

- 수지 : 아이디어 공유하고 싶다. → 결론적으로 Saint+ model을 사용해볼 예정이다.

- 현규 : feature 엔지리어링 관점에서 지속해서 문제를 풀었는지도 feature로 사용하면 좋을 것 같다.

- 익효 : timestamp에 관련된 feature를 사용해봤는데 각 문제를 푸는 시간을 계산하다가 마이너스 값이 나오는 경우도 있었다. → data를 정렬할 필요가 있다.

#### EDA를 잘 해봐야 될 것 같다!

#### 📢 **공지 : 팀이쿄 제출 규정**📢

1️⃣ **리더보드 제출할 때 멘트**
`[wandb run name] 이거는 어쩌구 저쩌구` ex) **[ryu_baseline]** hidden 256, lr 0.00005...

2️⃣ **리더보드 제출 후 wandb 수정**

`*<run_name>_acc:<acc score>_auroc:<auroc score>*`

3️⃣ **함께 볼 만 한 기록이면 tag 달기!(📁)**

4️⃣ **Command line 작성** 시 1번 보다는 `2번과 같이 실행`해주시면 따로 설명하지 않아도 **wandb를 통해 서로 상세 옵션을 공유할 수 있습니다!**

1. `python3 train.py`
2. `python3 train.py --seed 2021 --file_name train_data.csv --model_name ``model.pt`` --max_seq_len 50 --num_workers 2 --hidden_dim 256 --n_layers 3 --n_epochs 30 --batch_size 64 --lr 0.00005 --patience 10 --log_steps 5 --optimizer adamP --scheduler plateau --run_name ryu_baseline_msl50_lstmattn --model lstmattn`

※ ***run_name\***은 초기 설정에서 바꾸지 말 것! (리더보드 제출 기록 보고 검색해서 찾아봐야 하니까요!)
※ 얼마 없는 제출 기회를 좀 더 효율적으로 사용하고 함께 보자는 의미에서 적용하는 규정이니 번거롭지만 초기에 습관화 하면 좋을 것 같습니당 ㅎㅎ
모든 제출건이 어렵다면 제출 내역 중 상위권만이라도 적어주세여!!!!!!기록 방법에 대한 수정이나 피드백도 환영임댱!

#### 📢**공지 : 팀이쿄 제출 기회 분배 규정**📢

1. 매일 인당 1개씩 배분, 나머지 4개는 선착순
2. 제출기회 포기선언은 가급적 `12시 이전`에 해주시고, 늦더라도 **포기라고 카톡방에 남겨주세요!!!**
3. **익일 오전 8시 30분까지 남아있는 기회**는 기회를 잡은 누구라도 `임의 사용`할 수 있도록 허가하겠습니다
4. **제출 기회 분배에 대한 실시간 공지**는 소통이 좀 더 빠른 `카톡방`에서 하는 걸로 할게요!
---