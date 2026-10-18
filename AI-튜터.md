문제 풀이 중 막힌 학생에게 정답 대신 단계별 힌트를 제공하는 Gemini 기반 대화형 AI 튜터입니다.

문제 정보를 활용한 프롬프트 생성과 멀티턴 대화 관리, 외부 API 장애 대응 기능을 구현했습니다.

`Spring Boot 3.3` · `JPA` · `MySQL` · `Gemini API`

---

## 1. 주요 기능

| 영역 | 구현 내용 |
|:---|:---|
| 대화 세션 | 문제별 세션 생성·조회·종료 및 메시지 관리 |
| AI 응답 | 문제 정보와 대화 이력을 기반으로 Gemini 응답 생성 |
| 맞춤형 지도 | 과목·난이도에 따른 학습 지침 적용 |
| 장애 대응 | 지수 백오프 재시도, 대체 모델 전환, 안내 메시지 반환 |

## 2. AI 튜터 처리 흐름

```mermaid
flowchart LR
    A["문제 선택"] --> B["세션 생성"]
    B --> C["메시지 전송"]
    C --> D["문제 정보·대화 이력 조회"]
    D --> E["Gemini 호출"]
    E --> F["AI 응답 저장"]
    F --> G["응답 반환"]
```

**핵심 처리 방식**

- `studentId`와 `problemId`를 기준으로 문제 소유권 확인
- 세션별 USER·AI 메시지를 DB에 저장
- 이전 대화 이력을 순서대로 조회하여 Gemini에 전달
- 종료된 세션에는 추가 메시지 전송 제한

## 3. 핵심 설계

### 문제 기반 프롬프트

문제 원문과 과목·난이도 정보를 활용해 시스템 프롬프트를 구성합니다.

| 정보 | 활용 방식 |
|:---|:---|
| 문제 원문 | AI 응답의 학습 컨텍스트 |
| 과목 | 과목별 풀이·설명 방식 조정 |
| 난이도 | 힌트의 단계와 설명 수준 조정 |
| 대화 이력 | 이전 질문을 반영한 멀티턴 대화 |

학생이 스스로 풀이 과정을 이해하도록 정답을 바로 제공하기보다 힌트와 질문을 중심으로 응답하도록 구성했습니다.

### Gemini 장애 대응

외부 API 호출 실패에 대비하여 단계별 대응 로직을 적용했습니다.

```text
기본 모델 호출
    ↓ 실패
지수 백오프 재시도
    ↓ 최종 실패
대체 모델 호출
    ↓ 실패
안내 메시지 저장 및 반환
```

기본 모델 호출 시 지수 백오프를 적용하고, 최종 실패하면 대체 모델을 한 번 호출합니다.

대체 모델까지 실패하는 경우에는 사용자에게 안내 메시지를 반환하여 대화 요청이 외부 API 예외로 종료되지 않도록 처리했습니다.

## 4. 주요 코드

| 구현 | Source |
|:---|:---|
| 세션·메시지 API | [AiTutorController.java](https://github.com/h-ns-l0/onsaem/blob/main/backend/src/main/java/com/ieum/backend/domain/aitutor/controller/AiTutorController.java) |
| 대화 및 세션 관리 | [AiTutorService.java](https://github.com/h-ns-l0/onsaem/blob/main/backend/src/main/java/com/ieum/backend/domain/aitutor/service/AiTutorService.java) |
| 프롬프트 구성 | [GeminiPromptBuilder.java](https://github.com/h-ns-l0/onsaem/blob/main/backend/src/main/java/com/ieum/backend/domain/aitutor/service/GeminiPromptBuilder.java) |
| API 재시도·대체 모델 | [GeminiClient.java](https://github.com/h-ns-l0/onsaem/blob/main/backend/src/main/java/com/ieum/backend/domain/aitutor/service/GeminiClient.java) |

---

[[Home]] · [[인증과 계정]] · [[도메인 경계]] · [[강의 복습 파이프라인]] · [[복습 자동화 트러블슈팅]]
