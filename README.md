# 안녕하세요, 강지훈입니다 👋

**LLM이 함부로 판단하지 않게 만드는 근거 기반 AI 서비스**를 만듭니다.
숫자와 판정은 코드가 계산하고, 모델은 확인된 근거로만 답하게 설계하는 데 관심이 많습니다.
지금까지는 주로 **산업안전** 분야에서 RAG와 멀티 에이전트 서비스를 만들었습니다.

<br>

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<br>

## 📌 Projects

### 1. SIRENS: 근거 기반 안전보건 AI 브리핑 서비스
`2026.10.27 ~ 2026.12.10` · **SK Telecom 협업** 팀 프로젝트 (SKALA) · **AI 파트 개발**

중대재해 사이렌, 고용노동부 자료, 법령, 뉴스를 매일 자동 수집해서 안전보건 담당자별 맞춤 리포트와 사고 분석 보고서를 발행하는 서비스입니다.

- KOSHA 사이렌 OCR·구조화, 고용노동부 문서 6종 수집 파이프라인 구축 (청크 27,776개)
- LangGraph 조사 에이전트 4종(사고·법령·보도자료·판결)과 **근거·숫자 검증 작성기** 개발
- 근거 없는 문장·숫자 **0건**, 담당 분야 추천 정확도 **94.3%**, OCR 정확도 **100%**
- 테스트 956개, AWS EKS CronJob으로 매일 자동 운영

`Python` `LangGraph` `PostgreSQL + pgvector` `OCR` `AWS` `GitHub Actions`

👉 [프로젝트 자세히 보기](https://github.com/Illclass/sirens-portfolio)

<br>

### 2. ChemBridge: 외국인 작업자를 위한 다국어 화학물질 안전 RAG
`2026.10` · SKALA AI 서비스 개발 미니 프로젝트 · **화면·배포 담당**

반도체 공정 외국인 작업자가 자기 언어(한국어·중국어·베트남어·영어·크메르어)로 물으면 MSDS, KOSHA 지침, 법령 원문에서 근거를 찾아 출처와 함께 답합니다. 근거가 없으면 답하지 않고 담당자에게 넘깁니다.

- 5개 언어 화면, 추천 질문, 제품·장비 선택, **출처 원문 PDF와 인용 조항 바로 보기**, 음성 모드 개발
- Vue · 인증 서버 · RAG · 음성 서버 전체를 **Docker Compose**로 묶어 한 번에 실행되게 구성
- 팀 결과: 검색 hit@5 **56% → 100%**, 외국어 답변 85%, 환각 **0건**

`Vue` `FastAPI` `FAISS` `bge-m3` `Whisper` `Docker Compose`

👉 [저장소 보기](https://github.com/Illclass/ai-mini-project)

<br>

### 3. AI 스타트업 투자 평가 멀티 에이전트
`2026.09 ~ 2026.10` · SKALA 팀 프로젝트 · **RAG 문서 구성·기업 조사·검증 담당**

휴머노이드 로봇 스타트업(Figure AI, Apptronik, 1X)의 투자 적합성을 LangGraph 멀티 에이전트로 평가하고 5쪽 투자 보고서를 만듭니다. 최종 점수와 판정은 LLM이 아니라 Python 규칙으로 계산합니다.

- 평가 근거가 되는 기업 자료 15개와 시장 보고서 7개(113쪽) 조사·구성
- 에이전트 평가 결과를 원문 근거와 대조해 검증
- 팀 결과: 검색 Hit Rate@5 **0.906**, MRR@5 0.667

`LangGraph` `Agentic RAG` `Chroma` `OpenAI`

👉 [저장소 보기](https://github.com/Illclass/invest-agent) (팀 원본: [kyubin0973/invest-agent](https://github.com/kyubin0973/invest-agent))

