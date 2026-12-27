# 윤정우 · AI 서비스 개발

**AI가 내놓은 결과를 사용자가 확인하고 판단할 수 있게 만듭니다.**

주문 메일로 엑셀 견적 초안을 만드는 초기 도구를 단독 개발했습니다. 투자 학습 서비스에서는 매매 판단을 다섯 투자자 유형의 의견과 비교하는 화면과 API를 만들었습니다.

[포트폴리오 PDF · 14쪽](docs/portfolio/jeongwoo-yoon-ai-portfolio.pdf) · [GitHub](https://github.com/a77315829-byte) · [이메일](mailto:wjddn010108@naver.com)  
신한대학교 소프트웨어융합학과 · 2027년 2월 졸업 예정

## 대표 프로젝트

### [01 · ANTITUDE · 투자 판단 학습](https://github.com/a77315829-byte/Capstone-ver0.1)

**5인 팀장으로 학습 과정을 설계하고, 매매 판단을 입력해 결과를 비교하는 웹 화면과 API를 개발했습니다.**

- 팀원의 분석 모듈을 연결해 사용자가 자신의 판단과 다섯 투자자 유형의 의견을 비교할 수 있게 했습니다.
- 시나리오에서는 정해진 기준으로 점수를 계산하고 AI가 해설을 작성합니다. 관련 연구 RAISE에 제2저자로 참여해 PlatCon-26 최우수논문상을 받았습니다.

[가상 시세로 투자 비중 바꿔 보기](https://antitude.wjddn5829.chatgpt.site/) · [판단 비교 API 연동](https://github.com/a77315829-byte/Capstone-ver0.1/blob/main/app/src/services/judgment.service.ts) · [초기 실험](https://github.com/a77315829-byte/Capstone-demo) · [전역자금 플래너](https://github.com/a77315829-byte/antitude-defense)

### [02 · 열린문디자인 · AI 견적 자동화 (인턴)](https://github.com/a77315829-byte/yullinmoondesign_)

**주문 메일과 첨부파일로 엑셀 견적 초안을 만드는 초기 버전을 단독 개발했습니다.**

- **초기 개발** — 품목·규격·수량의 출처를 표시하고, 필수값이 빠지거나 단가가 불확실하면 견적서 생성을 막았습니다. [검토 코드](https://github.com/a77315829-byte/yullin-moon-design/blob/main/backend/app/services/review_service.py#L86-L206)
- **3인 팀 개발** — 업무 상담 화면과 API를 연결했습니다. 대화로 품목을 추가·교체·삭제해도 기존 엑셀에 이전 내역이 남던 문제를 해결했습니다. [수정 커밋](https://github.com/kimhonggyeong/OPENMOON_FRONT/commit/034fbb134158f528eb7ea7a0ffadf8bbc0263d90)
- **사내 환경 구축** — 사내 PC와 NAS를 연결해 별도 서버 구매 없이 여러 직원이 함께 접속할 수 있게 했습니다.
- **인턴 종료 후 검증** — 같은 가상 주문 20건에서 초기 버전은 12건, 로컬 수정본은 20건이 통과했습니다. [시험 조건과 결과](https://github.com/a77315829-byte/yullin-moon-design#검증-기록)

[가상 주문으로 견적 만들기](https://openmoon-quote.wjddn5829.chatgpt.site/) · [초기 단독 개발](https://github.com/a77315829-byte/yullin-moon-design) · [팀 버전과 담당 기능](https://github.com/a77315829-byte/yullinmoondesign_)

### [03 · Answerable · AI 모의면접 (SUMTECH Hackathon)](docs/portfolio/answerable.md)

**팀장으로 서비스를 기획하고, 답변에 따라 꼬리질문을 이어 가거나 다음 주제로 넘어가는 AI 면접 모듈을 개발했습니다.**

이미 설명한 내용은 다시 묻지 않고, AI 응답이 실패해도 다음 질문으로 진행하도록 했습니다. 팀은 **20팀 중 4위로 우수상**을 받았습니다.

[모의면접 데모](https://answerable.wjddn5829.chatgpt.site/) · [개인 포크](https://github.com/a77315829-byte/Answerable) · [담당 기능과 테스트 결과](docs/portfolio/answerable.md) · [꼬리질문 판단 코드](https://github.com/tgYun783/T-1Project/blob/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine/src/engine.ts#L670-L704) · [팀 저장소](https://github.com/tgYun783/T-1Project)

## 모델 개발·서비스·시뮬레이션

### [04 · 코딩 AI의 다음 행동 예측 · DACON](https://github.com/a77315829-byte/AI-Agent-Action-Prediction)

**5인 팀장으로 작업 이력 7만 건에서 다음 행동 14종을 예측하는 모델을 개발하고 최종 제출 모델을 선정했습니다.**

- 같은 대화가 학습과 검증에 섞이지 않게 분리했습니다. 행동 순서 보정으로 내부 점수가 약 0.0068 올랐지만, 로컬 샘플 5건은 모두 다른 세션이어서 보정할 연속 구간이 없었습니다.
- 공개 점수도 개선되지 않아 보정을 제외했습니다. Qwen과 LightGBM을 결합한 최종 구성은 **공개 Macro-F1 0.7894**를 기록했습니다.

[오류 수정 예시로 이해하기](https://project-lab.wjddn5829.chatgpt.site/#agent) · [제출 점수와 보정 실험](https://github.com/a77315829-byte/AI-Agent-Action-Prediction/blob/main/docs/RESULT_REPORT.md#L84-L123) · [검증에서 제외한 실험](https://github.com/a77315829-byte/AI-Agent-Action-Prediction/blob/main/docs/INVALID_EXPERIMENTS.md)

| 프로젝트 | 직접 맡은 일 | 확인하기 |
|---|---|---|
| [05 · Revealed · 선호 기반 프롬프트](https://github.com/a77315829-byte/preference-prompt-tool) | 시스템과 화면을 설계하고 문서 요약, 개인·팀 공간을 구현했습니다. 지침 비교는 공동 검증했습니다. | [웹 데모](https://revealed.wjddn5829.chatgpt.site/) · [코드](https://github.com/a77315829-byte/preference-prompt-tool/blob/master/engine/estimator.py#L37-L93) |
| [06 · SoccerMirrorGame · 3대3 축구](https://github.com/a77315829-byte/SoccerMirrorGame) | Unity 예제를 혼자 확장해 AI와 사람의 입력을 분리하고 경기 상태를 동기화했습니다. | [웹 경기](https://project-lab.wjddn5829.chatgpt.site/#soccer) · [코드](https://github.com/a77315829-byte/SoccerMirrorGame/blob/main/Assets/ML-Agents/Examples/Soccer/Scripts/ADD/NetPlayerInput.cs) |
| [07 · MOLE · 화학 학습](https://github.com/a77315829-byte/MOLE) | 8인 팀에서 Unity 논문 검색·초록 조회와 공통 화면을 개발했습니다. | [웹 데모](https://mole.wjddn5829.chatgpt.site/) · [코드](https://github.com/a77315829-byte/MOLE/blob/main/MOLE_UNITY/Assets/Jungwoo/Jungwoo_Scripts/PaperFetcher.cs#L154-L245) |
| [08 · FLYHIGH · 드론 관제](https://github.com/a77315829-byte/flyhigh-drone-gcs) | 관제 프로그램을 단독 개발하고 복귀 후 예상 잔량이 부족하면 명령을 차단했습니다. | [모의 비행](https://project-lab.wjddn5829.chatgpt.site/#flight) · [코드](https://github.com/a77315829-byte/flyhigh-drone-gcs/blob/main/flyhigh_gcs.py#L3437-L3551) |
| [09 · AI 생성 텍스트 판별](https://github.com/a77315829-byte/AI-Generated-Text-Detection) | 원문과 교정문을 짝짓고 GPU 4개에 추론 작업을 나눠 문단 ID순으로 결과를 합쳤습니다. | [사례 해설](https://project-lab.wjddn5829.chatgpt.site/#text) · [코드](https://github.com/a77315829-byte/AI-Generated-Text-Detection/blob/main/split_and_run.py) |

웹에서는 가상 데이터와 준비한 예시를 사용합니다. 축구와 드론은 브라우저용 모의 환경이며 두 경진대회는 예시와 제출 결과를 구분해 설명합니다.

## 연구와 수상

- **SUMTECH Hackathon 우수상** · AI·SW중심대학협의회장상 · [Answerable](docs/portfolio/answerable.md) · 2026.10.30
- **SW Start-Up Festa 총장상** · 전역자금 플래너 기획과 웹 개발, 발표를 맡았습니다.
- **PlatCon-26 최우수논문상** · 투자 판단 평가 연구 RAISE에 제2저자로 참여했습니다.
- **신한대학교 창업경진대회 금상** · MOLE 팀이 수상했습니다.
- **학술대회 논문 3편 제2저자** · RAISE, 드론 임무 작성 연구 VIMAS, 3D 화학 학습 연구 EduMoleculAR. VIMAS는 개인 프로젝트 FLYHIGH와 별개입니다.
- **프로그램 저작권 등록** · FLYHIGH Drone GCS, 제C-2026-031893호.

## 교육과 협업

라오스국립대학교에서 직접 확장한 축구 게임을 시연하고 AI 생성 글 판별을 멘토링했습니다. 동료의 제안에 따라 기초 중심으로 수업을 조정했고, 멘토링한 현지 팀은 최종 발표에서 1위를 기록했습니다. 인천청선학교에서는 사회복무 이후에도 교육 봉사를 이어가며 학생들의 수업 참여와 학교생활을 299시간 지원했습니다.
