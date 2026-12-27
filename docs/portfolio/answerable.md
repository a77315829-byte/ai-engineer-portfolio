# 09 · Answerable · AI 모의면접

**팀장으로 서비스 전체를 기획하고, 지원자의 답변에 따라 꼬리질문을 선택하는 면접 모듈을 개발했습니다.**

SUMTECH Hackathon 2026 · 2026.10.29 – 10.30 · **20팀 중 4위, 우수상(AI·SW중심대학협의회장상)**

[데모 열기](https://answerable.wjddn5829.chatgpt.site/) · [개인 포크](https://github.com/a77315829-byte/Answerable) · [팀 저장소](https://github.com/tgYun783/T-1Project) · [면접 모듈](https://github.com/tgYun783/T-1Project/tree/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine) · [전체 포트폴리오](../../README.md)

## 데모에서 확인할 수 있는 것

첫 화면의 **처음이라면 튜토리얼**에서 경험 정리부터 면접 결과 확인까지 8단계로 살펴볼 수 있습니다.

1. 가상 자소서를 선택해 면접을 시작합니다.
2. “팀과 같이 프로젝트를 진행했습니다”라고 답한 뒤, 본인 기여를 묻는 질문에 예시 답변을 넣어 보세요. 다음 질문은 결과를 검증한 방법으로 이어집니다.
3. 면접 결과에서 수정 제안을 선택하고 자소서에 반영된 문장을 확인합니다.

팀의 경험 정리·자소서 작성·제출 전 점검 화면에 포트폴리오용 면접 화면을 추가했습니다. 원본 면접 모듈을 브라우저에서 실행하고 AI 응답은 규칙으로 재현합니다. 실제 계정이나 서버 DB에 연결하지 않습니다. 가상 자료로만 체험해 주세요.

## 어떤 문제를 풀었나

자기소개서에 쓴 경험 중 면접에서 구체적으로 설명하기 어려운 부분을 미리 찾는 서비스입니다. 지원자가 이미 답한 내용을 되묻지 않도록, AI가 제안한 꼬리질문을 서버에서 한 번 더 확인했습니다.

### 면접 예시

> **면접관**　팀 프로젝트에서 직접 맡은 일은 무엇인가요?  
> **지원자**　주문서에서 수량이 빠지면 견적 생성을 막는 기능을 만들었습니다.  
> **꼬리질문**　수량이 빠진 주문을 제대로 걸러내는지 어떻게 확인했나요?

설명을 위해 작성한 예시입니다. 담당 업무는 이미 밝혔으므로 그 내용을 반복하지 않고 검증 방법을 묻습니다.

## 직접 맡은 일

| 구분 | 구현 내용 | 근거 |
|---|---|---|
| 기획·설계 | 자기소개서에서 설명하기 어려운 부분을 찾아 연습하는 흐름을 설계했습니다. | [면접 설계 커밋](https://github.com/tgYun783/T-1Project/commit/2cc9ab01734ae4a144304769bc04fb46758582cd) |
| 꼬리질문 판단 | 실무·임원 면접관의 본질문을 2개씩 구성했습니다. AI가 근거로 든 답변 ID가 존재하는지, 이미 설명한 항목인지 확인하고 본질문당 꼬리질문을 최대 2개로 제한했습니다. | [판단 로직](https://github.com/tgYun783/T-1Project/blob/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine/src/engine.ts#L658-L704) |
| 예외 처리 | AI가 질문을 생성하지 못하면 기본 질문을 사용하고, 꼬리질문 판단에 실패하면 다음 본질문으로 넘어가게 했습니다. | [테스트](https://github.com/tgYun783/T-1Project/blob/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine/test/engine.test.ts#L71-L204) |
| API 연동 | 면접 시작, 답변 저장, 건너뛰기, 종료, 결과 조회와 자기소개서 수정 제안 승인·거절을 NestJS API로 연결했습니다. | [컨트롤러](https://github.com/tgYun783/T-1Project/blob/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine/nest/interview.controller.ts#L60-L116) |

팀원이 도메인 연결과 서비스 배포를 담당했습니다.

## 면접 모듈 검증

**TypeScript 타입 검사 통과 · 테스트 55개 통과, 2개 건너뜀**  
대회 종료 후 [팀 저장소의 공개 버전](https://github.com/tgYun783/T-1Project/tree/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9)에서 면접 모듈만 다시 실행한 결과입니다.

| 확인한 범위 | 결과 |
|---|---|
| 면접 진행과 예외 처리 | 25개 통과 |
| 모델 호출과 응답 처리 | 11개 통과 |
| 면접 기록과 수정 제안 등 명세 확인 | 11개 통과 |
| NestJS API | 8개 통과 |
| 실제 MongoDB 연결 | 연결 환경이 없어 2개 건너뜀 |

`interview-engine` 폴더에서 `npm ci --ignore-scripts` 후 `npm run check`를 실행했습니다. 테스트용 응답으로 분기와 예외 처리를 확인했습니다. 실제 AI의 질문 품질과 배포된 서비스 전체는 평가하지 않았습니다.

[모듈 개발 커밋](https://github.com/tgYun783/T-1Project/commit/ec4e8b978db604dc3352d057022724980965e3c9) · [NestJS 연동 커밋](https://github.com/tgYun783/T-1Project/commit/3801885561b1c042bc323689f0e7116755de323e) · [면접 기록·수정 제안 연동 커밋](https://github.com/tgYun783/T-1Project/commit/3052aaa1d2fd65fe365c565a65e51c7045dcc114)
