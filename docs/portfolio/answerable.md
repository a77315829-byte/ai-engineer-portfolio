# Answerable · AI 모의면접

**팀장으로 서비스 전체를 기획하고, 지원자의 답변에 따라 꼬리질문을 선택하는 면접 모듈을 개발했습니다.**

SUMTECH Hackathon 2026 · 2026.10.29 – 10.30 · **20팀 중 5위, 우수상(AI·SW중심대학협의회장상)**

[팀 저장소](https://github.com/tgYun783/T-1Project) · [면접 모듈](https://github.com/tgYun783/T-1Project/tree/6cf8b2ba6dbe920a95bdc44f324abe23e4b962a9/interview-engine) · [전체 포트폴리오](../../README.md)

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
