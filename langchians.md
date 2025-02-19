## 학습 목차
1. ChatGPT의 개념과 원리
1) LLM이란?(10)
2) ChatGPT는 왜 가장 유명해졌을까?
3) ChatGPT 말고 다른 LLM!
2. LangChain의 개념과 원리
1) ChatGPT의 한계를 보완하는 알고리즘
2) LangChain의 종류와 역할
3) LangChain으로 할 수 있는 것
3. LangChain으로 나만의 챗봇 만들기
1) PDF 챗봇 구축하기
2) Word 챗봇 구축하기
3) Youtube 내용 요약하기

## LangChain을 왜 써야할까?
1. 정보 접근 제한
ChatGPT(GPT-3.5)는 2021년까지의 데이터를 학습한 LLM(초거대언어모델)이므로,
2022년부터의 정보에 대해서는 답변을 하지 못하거나, 거짓된 답변을 제공한다.
Vectorstore 기반 정보 탐색 or Agent 활용한 검색 결합
•2. 토큰 제한
ChatGPT에서 제공하는 모델인 GPT-3.5와 GPT-4는 각각 4096, 8192토큰이라는 입력 토큰 제한이 존재한다.
TextSplitter를 활용한 문서 분할
•3. 환각현상(Hallucination)
Fact에 대한 질문을 했을 때, 엉뚱한 대답을 하거나 거짓말을 하는 경우가 많다.
주어진 문서에 대해서만 답하도록 Prompt 입력

## ChatGPT 한계 개선 방법
Fine-tuning:
• N-shot Learning:
기존 딥러닝 모델의 weight를 조정하여 원하는 용도의 모델로 업데이트 합니다.
0개~n개의 출력 예시를 제시하여, 딥러닝이 용도에 알맞은 출력을 하도록 조정합니다.
• In-context Learning: 문맥을 제시하고, 이 문맥 기반으로 모델이 출력하도록 조정합니다.

## LangChain의 구조
• LangChain
LLM
Prompts
Index
Memory
Chain
Agents
: 초거대 언어모델로, 생성 모델의 엔진과 같은 역할을 하는 핵심 구성 요소
01|11: GPT-3.5, PALM-2, LLAMA, StableVicuna, WizardLM, MPT,'"
: 초거대 언어모델에게 지시하는 명령문
91: Prompt Templates, Chat Prompt Template, Example Selectors, Output Parsers
: LLM이 문서를 쉽게 탐색할 수 있도록 구조화 하는 모듈
011|: Document Loaders, Text Splitters, Vectorstores, Retrievers,"
: 채팅 이력을 기억하도록 하여, 이를 기반으로 대화가 가능하도록 하는 모듈
0|1|: ConversationBufferMemory, Entity Memory, Conversation Knowledge Graph Memory,...
: LLM 사슬을 형성하여, 연속적인 LLM 호출이 가능하도록 하는 핵심 구성 요소
01|: LLM Chain, Question Answering, Summarization, Retrieval Question/Answering,"
: LLM이 기존 Prompt Template으로 수행할 수 없는 작업을 가능케하는 모듈
0i|1|: Custom Agent, Custom MultiAction Agent, Conversation Agent,.

## PDF 챗봇 구축
문서를 기반으로 챗봇을 구축할 경우, 아래와 같은 과정을 통해 대화가 가능하도록 합니다.

1. 문서 업로드 | 2. 문서 분할 | 3. 문서 임베딩 | 4. 임베딩 검색 | 5. 답변 생성
-- | -- | -- | -- | --
Document Loader | Text Splitter | Embed to Vectorstore | VectorStore Retriever --- | QA Chain

PyPDFLoader를 활용한 문서 가져오기 | PDF 문서를 여러 문서로 분할 | LLM이 이해할 수 있도록 문서 수치화 | 질문과 연관성이 높은 문서 추출 | 질문과 연관성이 높은 문서
-- | -- | -- | -- | --
