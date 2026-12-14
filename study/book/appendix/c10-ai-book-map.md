# 부록 C AI·머신러닝 · C.10 읽을 책 지도 — 목차로 고르는 AI 책 8권

> 부록

## 들어가며

C.2.1의 "책·강의 갱신" 표는 책마다 한 줄씩만 적었다. 한 줄로는 "그래서 나는 무엇부터 읽지?"에 답하기 어렵다. 이 절은 그 8권을 하나씩 열어 **목차**를 보고, 이 책의 어느 장과 이어지는지, 어떤 순서로 읽으면 좋은지 정리한다.

근거 수준을 먼저 밝힌다. 8권 모두 **공식 사이트나 공식 저장소에서 목차를 직접 확인**했다(2026-12). 하지만 본문을 다 읽은 것은 아니다. 그래서 "이 책은 이렇다"는 평가는 목차, 저자·출판사의 소개 문구, 그리고 Hacker News 스레드에서 여러 사람이 한 말에 기댄다. 커뮤니티 평가는 출처 등급상 **트렌드 기록**이다.

---

## C.10.0 30초 직관 — 지도 없이 서점에 가면

AI 책 코너에 가면 두꺼운 책이 수십 권이다. 제목만 보고 고르면 셋 중 하나가 된다. 너무 어려워서 2장에서 멈추거나, 너무 쉬워서 아는 얘기만 읽거나, 내가 하려는 일과 상관없는 책을 끝까지 읽는다.

목차는 책의 **지도**다. 목차를 보면 그 책이 어디서 출발해 어디까지 데려가는지 보인다. 그리고 내 목적지가 정해져 있으면, 지도 한 장으로 책을 고를 수 있다.

**한 줄 요약**: 책은 제목이 아니라 **목차와 내 목적지**로 고른다.

---

## C.10.1 고르는 기준 — 질문 셋

```mermaid
flowchart TD
  Q1{"무엇을 하고 싶나?"}
  Q1 -->|"원리를 이해하고 싶다"| P1["원리 길<br/>Fleuret → Prince → SLP3"]
  Q1 -->|"LLM을 직접 만들어 보고 싶다"| P2["만들기 길<br/>Raschka → Scaling Book"]
  Q1 -->|"LLM으로 제품을 만들어야 한다"| P3["제품 길<br/>Huyen → C.9 사례"]
  Q1 -->|"AI 분야 전체 지도가 필요하다"| P4["지도 길<br/>AIMA 필요한 부만"]
  P1 --> Q2{"수학이 막히나?"}
  Q2 -->|"예"| M["부록 B 수학 + 3Blue1Brown"]
```

*(도식 설명: 먼저 목적을 정한다. 원리 이해가 목적이면 Fleuret·Prince·Jurafsky & Martin, LLM을 직접 만들어 보려면 Raschka와 How To Scale Your Model, LLM으로 제품을 만들려면 Huyen, 분야 전체 지도가 필요하면 Russell & Norvig에서 필요한 부만 읽는다. 원리 길에서 수학이 막히면 부록 B와 3Blue1Brown으로 돌아간다.)*

셋째 기준은 **값과 형태**다. 8권 중 5권은 온라인에서 무료로 읽을 수 있다. 무료인 책은 먼저 한 장을 읽어 보고 맞는지 확인할 수 있다는 것이 큰 장점이다.

| 책 | 목적 | 수학 부담 | 코드 | 값 |
|---|---|---|---|---|
| Fleuret, *Little Book of DL* | 원리 (요약) | 중 | 거의 없음 | 무료 PDF |
| Prince, *Understanding Deep Learning* | 원리 (본격) | 중~상 | 장마다 노트북 | 무료 PDF |
| Jurafsky & Martin, *SLP3* | 언어 모델 원리 | 중 | 적음 | 온라인 무료 |
| Chollet, *Deep Learning with Python* 3판 | 원리 + 실습 균형 | 하~중 | 많음 | 온라인 무료 |
| Raschka, *Build an LLM (From Scratch)* | 만들기 | 하~중 | 핵심 | 코드 무료, 책 유료 |
| *How To Scale Your Model* | 만들기 (규모) | 중~상 | JAX | 무료 |
| Huyen, *AI Engineering* | 제품 | 하 | 적음 | 유료 (한국어판 있음) |
| Russell & Norvig, *AIMA* 4판 | 전체 지도 | 중 | 의사코드 | 유료 |

*(표 설명: 원리를 짧게 보려면 Fleuret, 본격적으로는 Prince, 언어 모델은 Jurafsky & Martin, 실습과 균형은 Chollet이다. 직접 만들기는 Raschka와 Scaling Book, 제품은 Huyen, 전체 지도는 AIMA다. 수학 부담과 코드 양은 목차와 소개 문구로 가늠한 것이다.)*

---

## C.10.2 책별로 목차 읽기

### C.10.2.1 Simon Prince, *Understanding Deep Learning* (MIT Press, 2023)

**한 줄**: 그림이 많은 딥러닝 이론 교과서. HN 스레드에서 한 사람은 "단연 가장 좋은 출발점"이라고 했고, 다른 사람은 "모든 장에 무료 주피터 노트북이 있다"고 했다.

공식 사이트에서 확인한 장 이름을 묶으면 다음과 같다(장 번호와 정확한 순서는 확인하지 못했다).

| 묶음 | 장 |
|---|---|
| 기초 | Introduction · Supervised learning · Shallow neural networks · Deep neural networks · Loss functions · Gradients and initialization · Measuring performance · Regularization |
| 구조 | Convolutional networks · Residual networks · Transformers · Graph neural networks |
| 생성 모델 | Unsupervised learning · Normalizing flows · Variational autoencoders · Diffusion models |
| 그 밖 | Reinforcement learning · Why does deep learning work? · Deep learning and ethics |

*(표 설명: 앞부분은 지도학습·신경망·손실·초기화·정규화 같은 기초, 가운데는 CNN·ResNet·트랜스포머·GNN 같은 구조, 뒷부분은 정규화 흐름·VAE·확산 모델 같은 생성 모델과 강화학습, "딥러닝은 왜 되나", 윤리를 다룬다.)*

**이 책과 이어지는 곳**: 기초 묶음 ↔ C.1.4·C.3.2(역전파), Transformers ↔ C.4.3, "Why does deep learning work?" ↔ C.3.3 표현 학습.

**읽는 법**: 기초 묶음을 순서대로 읽고, 구조와 생성 모델은 필요한 장만 고른다. 장마다 딸린 노트북을 직접 돌려 본다.

### C.10.2.2 Sebastian Raschka, *Build a Large Language Model (From Scratch)* (Manning)

**한 줄**: GPT형 모델을 처음부터 코드로 짓고, 사전학습하고, 파인튜닝까지 하는 책. 코드 저장소는 무료다. HN 스레드에서 여러 사람이 이름을 꺼낸 저자다.

| 장 | 내용 | 이 책에서 닿는 곳 |
|---|---|---|
| 1 | LLM 이해하기 (코드 없음) | C.2.4 LLM이란 |
| 2 | 텍스트 데이터 다루기 | C.4.2 토큰화와 임베딩 |
| 3 | 어텐션 메커니즘 구현 | C.4.3 어텐션과 트랜스포머 |
| 4 | GPT 모델 처음부터 구현 | C.4.3.6 전체 구조 |
| 5 | 레이블 없는 데이터로 사전학습 | C.3.1 자기지도 학습 |
| 6 | 분류를 위한 파인튜닝 | C.3.4 파인튜닝 |
| 7 | 지시를 따르도록 파인튜닝 | C.5.1 RLHF와 정렬 |
| 부록 A·D·E | PyTorch 입문 · 학습 루프 꾸미기 · LoRA | C.3.4.1 PEFT |

*(표 설명: 1장 개념에서 시작해 2장 텍스트 처리, 3장 어텐션, 4장 GPT 구조, 5장 사전학습, 6~7장 파인튜닝으로 이어지고, 부록에서 PyTorch 기초와 LoRA를 다룬다. 이 책의 C.3·C.4·C.5와 거의 장마다 짝이 맞는다.)*

**읽는 법**: 우리 부록 C.4를 먼저 읽고 Raschka 3장을 따라 치면, 수식으로 본 어텐션이 코드로 굳는다. 노트북을 그대로 실행하기보다, 한 셀씩 다시 쳐 본다(C.2.5 카파시 접근법과 같은 방식).

### C.10.2.3 Chip Huyen, *AI Engineering* (O'Reilly)

**한 줄**: 파운데이션 모델로 제품을 만드는 전 과정. 저자 저장소에 직접 "**튜토리얼 책이 아니라서 코드가 많지 않다**"고 적혀 있다. 한국어판(한빛미디어)이 있다.

| 장 | 제목 | 이 책에서 닿는 곳 |
|---|---|---|
| 1 | 파운데이션 모델로 AI 애플리케이션 만들기 입문 | C.2.4 |
| 2 | 파운데이션 모델 이해하기 | C.4·C.5 |
| 3 | 평가 방법론 | 17.3 게이트, C.9 평가 |
| 4 | AI 시스템 평가 | C.9.2.3 기준값 |
| 5 | 프롬프트 엔지니어링 | A.3.3 |
| 6 | RAG와 에이전트 | **C.9 검색으로 답하는 챗봇**, 16.3 컨텍스트 |
| 7 | 파인튜닝 | C.3.4 |
| 8 | 데이터셋 엔지니어링 | C.3.1 학습 신호 |
| 9 | 추론 최적화 | 9장 성능과 스케일 |
| 10 | AI 엔지니어링 아키텍처와 사용자 피드백 | 10장 설계의 출발점 |

*(표 설명: 앞 두 장은 파운데이션 모델 입문, 3~4장은 평가, 5장은 프롬프트, 6장은 RAG와 에이전트, 7~8장은 파인튜닝과 데이터, 9장은 추론 최적화, 10장은 전체 아키텍처와 피드백 루프다. 평가에 두 장을 쓴다는 점이 눈에 띈다.)*

저장소의 소개는 이 책이 답하려는 질문을 이렇게 나열한다. 이 AI 앱을 만들어야 하나? 앱을 어떻게 평가하나, AI로 AI를 평가해도 되나? 환각은 왜 생기고 어떻게 잡나? RAG는 왜 통하나? 언제 파인튜닝하고 언제 하지 말아야 하나? 데이터는 얼마나 필요한가? 어떻게 더 빠르고 싸고 안전하게 만드나? 계속 나아지는 피드백 루프는 어떻게 만드나?

**읽는 법**: C.9를 먼저 읽고 6장(RAG)과 3~4장(평가)을 읽으면, 우리가 겪은 일(기준값, 미응답, 평가 표본이 작은 문제)이 어디에 놓이는지 보인다. 같은 저자의 *Designing Machine Learning Systems*는 전통 ML 쪽 짝이라고 저자가 밝힌다.

### C.10.2.4 François Chollet·Matthew Watson, *Deep Learning with Python* 3판 (Manning)

**한 줄**: Keras를 만든 사람의 딥러닝 입문서. 3판은 **전면 개정**으로, 트랜스포머, 직접 만드는 GPT형 LLM, 확산 모델 이미지 생성 장이 새로 들어갔고 온라인에서 무료로 읽을 수 있다.

| 묶음 | 장 |
|---|---|
| 기초 (1~7) | 딥러닝이란 · 신경망의 수학 재료 · **TensorFlow, PyTorch, JAX, Keras 입문** · 분류와 회귀 · ML 기본 · ML의 보편적 작업 흐름 · Keras 깊이 보기 |
| 비전 (8~12) | 이미지 분류 · ConvNet 구조 패턴 · ConvNet이 배운 것 해석 · 이미지 분할 · 객체 탐지 |
| 순서·언어 (13~16) | 시계열 예측 · 텍스트 분류 · 언어 모델과 트랜스포머 · 텍스트 생성 |
| 생성·실전 (17~20) | 이미지 생성 · 실전 모범 사례 · AI의 미래 · 결론 |

*(표 설명: 1~7장은 기초와 프레임워크, 8~12장은 이미지 분류·분할·탐지, 13~16장은 시계열과 언어 모델, 17~20장은 이미지 생성과 실전 조언이다. 3장이 TensorFlow·PyTorch·JAX·Keras를 함께 다룬다.)*

**반대 의견에 대해**: HN에서 "2026년에 Keras 기반 책은 권하지 않는다"는 말이 나왔다. 목차를 보면 3장부터 PyTorch·JAX를 함께 다루므로, "Keras만 배우는 책"이라는 걱정은 3판에는 덜 맞는다. 다만 예제의 중심이 Keras인 것은 사실이니, PyTorch로만 일할 계획이면 Raschka나 Prince 노트북이 더 바로 쓰인다.

**이 책과 이어지는 곳**: 5~6장 ↔ C.1.4 ML 기초, 11~12장 ↔ C.6·C.7 YOLO와 SAM, 15~16장 ↔ C.4.

### C.10.2.5 François Fleuret, *The Little Book of Deep Learning*

**한 줄**: 189쪽짜리 무료 요약서. PDF 첫머리에 "**휴대폰 화면에 맞춰 편집했다**"고 적혀 있다. 이동 중에 읽거나 복습용으로 좋다. HN에서 한 사람은 인쇄본을 여행 때 들고 다닌다고 했다.

| 부 | 확인한 항목 |
|---|---|
| 1부 (기초) | 데이터로 배우기 · 기저 함수 회귀 · 과소·과적합 · 모델의 종류 · GPU·TPU와 배치 · 텐서 · 손실 · 자기회귀 모델 · 경사하강 |
| 2부 Deep Models | 층의 개념 · 선형 층 · 활성화 · 풀링 · 드롭아웃 · 정규화 층 · 스킵 연결 · 어텐션 층 · 토큰 임베딩 · 위치 인코딩 · MLP · CNN · 어텐션 모델 |
| 3부 Applications | 이미지 노이즈 제거 · 이미지 분류 · 텍스트 생성 · 이미지 생성 · 프롬프트 엔지니어링 · 양자화 · 어댑터 · 모델 병합 |

*(표 설명: 1부는 학습의 기본 개념과 계산 도구, 2부는 신경망을 이루는 층과 대표 구조, 3부는 이미지·텍스트 생성과 프롬프트·양자화·어댑터·모델 병합 같은 최근 응용이다. 1부의 정식 부 이름은 확인하지 못했다.)*

**읽는 법**: 다른 책을 읽기 **전에** 한 번 훑어 지도를 얻고, 읽은 **뒤에** 다시 훑어 복습한다. 짧은 대신 설명이 촘촘해서, 처음 보는 개념을 이 책만으로 익히기는 어렵다.

### C.10.2.6 Dan Jurafsky·James H. Martin, *Speech and Language Processing* 3판 초안

**한 줄**: 자연어 처리의 표준 교과서. 3판은 계속 고쳐 가며 온라인에 공개된다. 확인한 최신판은 **2026년 8월 19일 공개본**이다.

| 권 | 장 |
|---|---|
| 1권 대형 언어 모델 | 1 Introduction · 2 Words and Tokens · 3 N-gram Language Models · 4 Logistic Regression and Text Classification · 5 Embeddings · 6 Neural Networks · 7 Transformers and Pretraining · 8 Post-training |
| 2권 고급 주제와 도구 | 9 Masked Language Models · 10 Interpretability (절반쯤 초안) · 12 Agents (아직 안 씀) · 13 Machine Translation · 15~17 음성(특징 추출·인식·합성) |
| 3권 언어 구조 주석 | 19 구문 분석 · 20 의존 구문 분석 · 21 정보 추출 · 22 의미역 · 23 감정 어휘 · 24 상호참조 · 25 담화 · 26 대화 |

*(표 설명: 1권은 토큰·n-gram·로지스틱 회귀·임베딩·신경망·트랜스포머와 사전학습·사후 학습으로 LLM까지 오는 길, 2권은 BERT류 모델·해석 가능성·에이전트·번역·음성, 3권은 문장 구조 분석이다. 2권의 일부 장은 아직 초안이거나 비어 있다.)*

공개 페이지에는 이번 판에서 저자들이 Claude Opus 5에게 연습문제 제안과 앞 8장의 오류 찾기를 맡겼다는 메모도 있다. 교과서도 이제 AI와 함께 고친다.

**이 책과 이어지는 곳**: 2장 ↔ C.4.2 토큰화, 5장 ↔ C.4.2·C.9(임베딩 검색), 7장 ↔ C.4.3, 8장 ↔ C.5.1 정렬.

**읽는 법**: 1권만 읽어도 LLM까지 닿는다. 장마다 PDF와 슬라이드가 따로 있어 한 장씩 읽기 좋다.

### C.10.2.7 *How To Scale Your Model* (온라인 공개 책)

**한 줄**: 모델 구조를 **하드웨어와 확장성**의 눈으로 읽는 온라인 책. jax-ml 사이트에 무료로 공개돼 있다(저자 목록은 원문 참고). 첫 장은 이렇게 시작한다. "알고리즘은 세 가지에 묶인다. **계산, 통신, 메모리.**"

| 부 | 장 |
|---|---|
| 1부 기초 | 1 루프라인 분석 입문 · 2 TPU를 생각하는 법 · 3 행렬을 쪼개 곱하는 법 |
| 2부 트랜스포머 | 4 알아야 할 트랜스포머 수학 (FLOPs, 파라미터 수, KV 캐시 크기) · 5 학습 병렬화 (FSDP, Megatron, 파이프라인) · 6 LLaMA 3를 TPU로 학습하기 · 7 추론의 모든 것 · 8 LLaMA 3 서빙 |
| 3부 실습 | 9 TPU 코드 프로파일링 · 10 JAX로 TPU 프로그래밍 |
| 4부 | 11 결론과 더 읽을거리 · 12 GPU를 생각하는 법 (보너스) |

*(표 설명: 1부는 계산·통신·메모리 중 무엇이 병목인지 보는 루프라인 분석과 TPU 구조, 2부는 트랜스포머의 계산량과 학습·추론 병렬화, 3부는 프로파일링과 JAX 실습, 4부는 결론과 GPU 보너스 장이다.)*

**이 책과 이어지는 곳**: "계산·통신·메모리"는 2장 메모리 계층과 9장 성능 공학의 병목 찾기와 같은 질문이다. 7장(추론)의 지연·처리량 거래는 9.1의 p99 이야기와, KV 캐시는 C.4.3의 어텐션 비용과 이어진다.

**읽는 법**: TPU 중심이지만 1장과 4장은 하드웨어와 상관없이 쓸모 있다. GPU를 쓴다면 12장을 함께 본다. 모든 장에 직접 풀어 보는 문제가 있다.

### C.10.2.8 Stuart Russell·Peter Norvig, *Artificial Intelligence: A Modern Approach* 4판 (2021)

**한 줄**: AI 분야 전체의 표준 교과서. 7부 28장이다. HN에서는 "분야 전체 그림을 준다. 처음엔 필요한 ML·딥러닝·로보틱스 장만 읽으라"는 권고와, "최근 발전까지 담았는지는 모르겠다"는 말이 함께 나왔다.

| 부 | 장 | 이 책에서 닿는 곳 |
|---|---|---|
| I AI | 1 소개 · 2 지능형 에이전트 | 12장 AI 에이전트 |
| II 문제 풀이 | 3 탐색 · 4 복잡한 환경의 탐색 · 5 적대적 탐색과 게임 · 6 제약 만족 | E.4 BFS/DFS·그리디 |
| III 지식·추론·계획 | 7 논리 에이전트 · 8~9 1차 논리와 추론 · 10 지식 표현 · 11 자동 계획 | — |
| IV 불확실성 | 12 불확실성 정량화 · 13~14 확률 추론 · 15 확률 프로그래밍 · 16~18 의사결정 | 부록 B.3 확률통계 |
| V 기계학습 | 19 예제로 배우기 · 20 확률 모델 학습 · 21 딥러닝 · 22 강화학습 | C.1·C.3 |
| VI 소통·지각·행동 | 23 자연어 처리 · 24 NLP를 위한 딥러닝 · 25 컴퓨터 비전 · 26 로보틱스 | C.4·C.6 |
| VII 결론 | 27 AI의 철학·윤리·안전 · 28 AI의 미래 | — |

*(표 설명: 1부는 에이전트라는 틀, 2부는 탐색, 3부는 논리와 계획, 4부는 확률과 의사결정, 5부는 기계학습과 딥러닝, 6부는 언어·비전·로보틱스, 7부는 윤리와 미래다. 딥러닝은 28장 중 몇 장일 뿐이라, 이 책은 "LLM 책"이 아니라 "AI 전체 지도"다.)*

**읽는 법**: 1~2장으로 "에이전트" 틀을 잡고, 필요한 부만 고른다. 탐색(2부)은 코딩테스트와도 겹친다.

---

## C.10.3 읽는 순서 — 네 갈래 길

```mermaid
flowchart LR
  subgraph A["원리 길"]
    A1["Fleuret 훑기"] --> A2["Prince 기초 묶음"] --> A3["SLP3 1권 5·7·8장"]
  end
  subgraph B["만들기 길"]
    B1["부록 C.4"] --> B2["Raschka 2~5장"] --> B3["Raschka 6~7장·LoRA"] --> B4["Scaling Book 1·4·7장"]
  end
  subgraph C["제품 길"]
    C1["Huyen 1~2장"] --> C2["Huyen 3~4장 평가"] --> C3["Huyen 6장 RAG"] --> C4["부록 C.9 사례"]
  end
  subgraph D["지도 길"]
    D1["AIMA 1~2장"] --> D2["필요한 부만"]
  end
```

*(도식 설명: 원리 길은 Fleuret로 지도를 얻고 Prince 기초 묶음을 읽은 뒤 SLP3의 임베딩·트랜스포머·사후 학습 장으로 간다. 만들기 길은 부록 C.4를 읽고 Raschka 2~5장으로 모델을 짓고 6~7장과 LoRA로 파인튜닝한 뒤 Scaling Book의 루프라인·트랜스포머 수학·추론 장으로 규모를 본다. 제품 길은 Huyen 입문 장, 평가 장, RAG 장을 읽고 부록 C.9 사례와 견준다. 지도 길은 AIMA 1~2장 뒤 필요한 부만 읽는다.)*

어느 길이든 **한 권을 끝까지 읽을 필요는 없다.** C.2.1의 페이싱과 같다. 개념(우리 노트) → 그 개념을 다루는 책의 한 장 → 직접 쳐 보기 → 다음 개념.

---

## C.10.4 반대 의견 — 그래도 책인가

같은 HN 스레드에는 책 자체를 의심하는 목소리도 많았다. 그대로 옮긴다.

- **"책이 나올 즈음이면 이미 낡았다."** 그래서 웹 가이드와 논문을 읽으라는 주장이다. → 이 절이 목차에 날짜를 단 이유다. 다만 손실·경사하강·어텐션 같은 기초는 몇 년 사이에 바뀌지 않는다. **기초는 책, 최신은 논문**으로 나눈다.
- **"딥러닝의 수학은 생각보다 깊지 않다. 반쯤 농담으로 '블루칼라 일'이라고들 한다."** 전기 기술자에 빗대면, 전기의 기본 원리는 단순하고 일의 어려움은 그 원리를 현실에서 불 안 나게 돌아가게 하는 세부에 있다는 것이다. → 수학 완주보다 **만들어 보기**가 먼저라는 이 책의 태도(C.2.1)와 같다.
- **"LSTM부터 오늘까지 10년치를 각각 다른 책으로 몇 달 동안 따라가는 건 생산적이지 않다. 끝나기 전에 지루해진다."** → 역사 순서가 아니라 **목적 순서**로 읽는다(C.10.3).
- **"책 대신 AI에게 물어 배워라."** → 설명을 듣는 데는 좋다. 하지만 서문의 «추론 기법»처럼, AI의 설명은 **원문으로 확인**한다. 목차가 있는 책은 그 확인의 기준점이 된다.
- **"읽은 것은 꼭 연습하라."** 짧지만 가장 많이 동의할 말이다.

**한 줄 요약**: 기초는 책으로, 최신은 논문으로, 설명은 AI에게, 확인은 원문으로.

---

## 정리 Q&A

#### Q1. LLM을 공부하려는 백엔드 개발자에게 첫 책 한 권을 고르라면?

- **① 결론 · WHAT** — 목적에 따라 다르다. 직접 만들어 원리를 잡으려면 Raschka, LLM으로 기능을 만들어야 하면 Huyen이다.
- **② 원리 · HOW** — Raschka는 토큰화 → 어텐션 → GPT → 사전학습 → 파인튜닝을 코드로 따라가므로 부록 C.3~C.5와 장마다 짝이 맞는다. Huyen은 평가·RAG·추론 최적화처럼 제품을 운영할 때 부딪히는 질문으로 짜여 있다.
- **③ 확장 · TRADE-OFF** — Raschka만 읽으면 운영(평가, 비용, 지연)이 비고, Huyen만 읽으면 모델 안쪽이 블랙박스로 남는다. 한쪽을 읽은 뒤 다른 쪽의 핵심 장(Raschka 3장, Huyen 6장)만 더한다.

#### Q2. 무료 책이 많은데, 유료 책을 살 이유가 있나?

- **① 결론 · WHAT** — 기초 원리는 무료 책으로 충분하다. 유료 책은 "실무 판단"을 정리해 둔 값이다.
- **② 원리 · HOW** — Prince·Fleuret·SLP3·Chollet·Scaling Book은 원리를 무료로 공개한다. Huyen처럼 평가·RAG·피드백 루프를 제품 관점으로 엮은 책은 무료 대안이 드물다.
- **③ 확장 · TRADE-OFF** — 무료 온라인판은 계속 고쳐지는 대신 판이 자주 바뀐다(SLP3은 2026-08판). 인용할 때는 날짜를 함께 적는다.

---

## 출처

**공식 사이트·저장소 (목차 확인, 2026-12)**
- ✔ 목차 — Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. https://udlbook.github.io/udlbook/ — 장 이름은 사이트에서 확인, 장 번호·순서는 미확인
- ✔ 목차 — Raschka, S. *Build a Large Language Model (From Scratch)*. Manning. https://github.com/rasbt/LLMs-from-scratch
- ✔ 목차 — Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly. https://github.com/chiphuyen/aie-book (README, chapter-summaries.md)
- ✔ 목차 — Chollet, F., Watson, M. *Deep Learning with Python*, 3rd ed. Manning. https://deeplearningwithpython.io/
- ✔ 목차 — Fleuret, F. *The Little Book of Deep Learning*. https://fleuret.org/public/lbdl.pdf (189쪽판)
- ✔ 목차 — Jurafsky, D., Martin, J. H. (2026). *Speech and Language Processing*, 3rd ed. draft (2026-08-19 공개본). https://web.stanford.edu/~jurafsky/slp3/
- ✔ 목차 — *How To Scale Your Model*. https://jax-ml.github.io/scaling-book/
- ✔ 목차 — Russell, S., Norvig, P. (2021). *Artificial Intelligence: A Modern Approach*, 4th ed. https://aima.cs.berkeley.edu/contents.html

**트렌드 기록**
- Hacker News, 「Ask HN: Technical books for learning AI?」 (2026-12-11). https://news.ycombinator.com/item?id=50854831
- Hacker News, 「Ask HN: What are the best resources today for learning AI/LLMs」 (2024-07-30). https://news.ycombinator.com/item?id=41105348

_본문을 다 읽은 책은 없다. 책에 대한 평가는 목차·소개 문구·커뮤니티 의견에 기댄 것이다._

---

## 함께 보기

- [C.2 학습 경로와 신경망 종류](c2-curriculum-and-nn-types.md) — C.2.1 커리큘럼과 자료 지도
- [C.3 학습 신호와 역전파](c3-learning-signal-and-backprop.md)
- [C.4 순서와 어텐션](c4-sequence-and-attention.md)
- [C.5 LLM 정렬·구조·논문](c5-llm-alignment-and-papers.md)
- [C.9 지어내지 않는 챗봇](c9-faq-chatbot-without-generation.md)
- [부록 B 수학](b-math.md)

---

## 다음으로

ML과 가장 닮은 이웃 분야, 컴퓨터 그래픽스로 간다.

👉 [부록 D 그래픽스와 Unity · D.1 컴퓨터 그래픽스](d1-graphics.md)
