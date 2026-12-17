# 1. 프로젝트 소개 
TaxHelper는 국가법령정보센터의 법령 및 판례 데이터를 검색하고, 검색된 근거를 바탕으로 답변을 생성하는 RAG 기반 세법 질의응답 서비스입니다.

이 저장소는 FastAPI 기반 AI Service로 다음 기능을 담당합니다.

- 사용자 자연어 질문 분석 및 검색 조건 생성
- Spring Boot 검색 API 호출 및 검색 결과 재정렬
- 법령·판례 근거를 활용한 LLM 컨텍스트 구성
- RabbitMQ 기반 비동기 답변 생성
- lease, heartbeat, attemptId를 활용한 Worker 작업 복구

법령·판례 데이터의 수집 및 저장은 별도의 Spring Boot Backend에서 담당합니다.

# 2. 시스템 구성
```text
사용자 질문
    ↓
Spring Boot Backend
- 질의 작업 요청
    ↓
FastAPI AI Service
- 자연어 질문 분석
- 법령명·세목·핵심 키워드 추출
    ↓
Spring Boot Backend · PostgreSQL
- 법령·판례 검색
- 작업 정보와 검색 근거 저장
    ↓
FastAPI AI Service
- 검색 결과 재정렬
- LLM 컨텍스트 구성
- job_id를 RabbitMQ에 발행
    ↓
RabbitMQ
- LLM 작업 대기
    ↓
FastAPI Worker
- 작업 상태를 PROCESSING으로 변경
- Ollama 기반 답변 생성
- 답변 저장 완료 후 메시지 ack
    ↓
Spring Boot Backend · PostgreSQL
- COMPLETED/FAILED 상태와 결과 저장
    ↓
사용자
- Spring Boot 작업 상태 및 결과 저장 API 연동
```

# 3. 주요 기능 및 개발 상태 

### 구현 완료
- 사용자 자연어 질문 분석
- 법령명·세목·핵심 법률 개념 추출
- Spring Boot 법령·판례 검색 API 연동
- 법률 개념 커버리지 기반 검색 결과 재정렬
- 법령 중심 경로에서 완전 단위와 제한적 인용을 구분한 LLM 컨텍스트 구성
- 기본·엄격·보충 검색을 병렬 실행하고 결과 통합
- 법령과 판례를 함께 활용한 Ollama 답변 생성
- 일반 JSON 및 SSE 스트리밍 응답 제공
- 답변에 사용된 법령·판례 출처 반환
- 동일 판례 출처 중복 제거
- 검색 결과 및 LLM 답변 인메모리 TTL 캐시
- 서버 시작 시 Ollama 워밍업
- 검색·모델 로드·첫 토큰·답변 생성 구간별 로깅
- RabbitMQ 기반 LLM 작업 비동기 처리
- `job_id` 기반 작업 발행 및 Worker 소비
- `PREPARING → WAITING → PROCESSING → COMPLETED/FAILED` 상태 관리
- Worker 1개와 `prefetch_count=1`을 이용한 순차 처리
- 답변과 작업 상태 저장 완료 후 RabbitMQ 메시지 수동 ack
- 작업 상태 및 완료 결과 조회
- Worker 장애 복구 기능 추가 


### LLM 근거 전달 검증 (2026-11-16)

고정 검색 응답을 사용한 동일 10문항에서 필수 법령 원문 보존은 기존 방식 **7/10 → 9/10**으로 증가했습니다. 9문항은 구조 경계가 확인된 완전 단위 8문항과 Q01의 제한적 인용 1문항입니다. 기존 성공 7문항의 회귀는 없으며, Q18은 필수 원문 미보존으로 남았습니다. 이 수치는 검색 Hit@5나 법률 답변 정확도가 아닙니다. 단서·참조 연결과 법률상 적용은 미확인입니다.

| 검증 대상 | 확인된 결과와 범위 |
|---|---|
| 서비스 입력 구성 | 실제 `prepare_chat → _build_payload`에서 실험 D와 컨텍스트 문자열이 10/10 동일했습니다. 검색 서버·DB·LLM은 호출하지 않았습니다. |
| 비동기 Worker 전달 | 실제 운영 메서드의 작업 등록·JSON 직렬화·발행·Worker 처리·최종 payload 생성 경로에서 단계별 컨텍스트가 10/10 동일했습니다. 외부 검색 응답, 저장·조회 HTTP 응답, 브로커 배달, LLM HTTP 응답은 모의 처리했습니다. |
| 문자 예산 | 최종 컨텍스트 10/10이 3,000자 이내였으며, Q01의 제한적 인용 표시도 유지됐습니다. |
| 추가 대조 | 작업 인수 응답 변조 탐지 1건이 통과했습니다. 위 10문항 보존 수치에 합산하지 않았습니다. |
| 실제 외부 시스템 E2E | 이번 변경에 대한 실제 Spring 컨트롤러·JPA·PostgreSQL 저장/조회, RabbitMQ 연결·소비·복구 및 실제 LLM 추론을 연결한 E2E는 **미검증**입니다. 답변 품질·토큰 수·성능도 이번 검증에서 측정하지 않았습니다. |

서비스 입력 통합 당시 관련 테스트 91개가 통과했습니다. 후속 Worker 검증은 고정 10건과 추가 대조 1건이며, 과거 테스트 건수를 재실행하거나 합산하지 않았습니다. 아래 과거 성능·동시 요청 측정값은 당시 환경의 결과이며, 이번 변경의 실제 E2E 검증을 대신하지 않습니다.

검증 근거는 별도 로컬 `TaxHelper-benchmarks/runs`에 보관되어 있으며, 이 저장소에 포함되지 않습니다.

- 원문 보존 비교: `20261116T130804928320+0900_joint-optional-budget_83a71831042c4f74beb9c5500d4808be/REPORT.md`
- 서비스 입력 통합: `20261116T132444472456+0900_service-D-integration_6145d8dc07cf4a13b3727633b73cab47/REPORT.md`
- 비동기 Worker 전달: `20261116T140504441053+0900_async-worker-delivery_13127761c4964cb18251741576759ae7/REPORT.md`

# 4. 실행 환경
### 구성 요소
- Python 3.12
- FastAPI
- Spring Boot Backend
- Ollama 
- LLM Model: `qwen3:4b-instruct-2507-q4_K_M`
- RabbitMQ
- FastAPI API Server
- FastAPI Worker

> 전체 질의응답 기능을 실행하려면 Spring Boot Backend, PostgreSQL, RabbitMQ, Ollama, FastAPI API Server와 Worker가 필요합니다.

### 환경변수 
```env
RETRIEVAL_SPRING_BASE_URL=http://localhost:8080

RETRIEVAL_OLLAMA_BASE_URL=http://localhost:11434
RETRIEVAL_OLLAMA_MODEL=qwen3:4b-instruct-2507-q4_K_M
RETRIEVAL_REQUEST_TIMEOUT_SEC=120

RABBITMQ_URL=amqp://guest:guest@localhost/
RABBITMQ_QUEUE=taxhelper.llm.jobs
```

# 5. 실행 방법
### 실행 전 준비
전체 질의응답 기능을 사용하려면 다음 서비스가 먼저 실행되어 있어야 합니다.

1. PostgreSQL 실행
2. Spring Boot Backend 실행
3. RabbitMQ 실행
4. Ollama 실행 및 모델 준비
5. FastAPI API Server 실행
6. FastAPI Worker 실행

### 관련 저장소

- **FastAPI AI Service**: 현재 저장소
- **Spring Boot Backend**: [TaxHelper-backend](https://github.com/mj-song00/TaxHelper-backend)


### Ollama 준비

로컬 환경에 Ollama가 설치되어 있어야 합니다.

사용할 모델을 내려받습니다.


```bash
ollama pull qwen3:4b-instruct-2507-q4_K_M
```

### 1. 저장소 복제

```bash
git clone -b ai-python https://github.com/mj-song00/taxhelper-ai-service.git
cd taxhelper-ai-service
```

### 2. 가상환경 생성
```
python -m venv .venv
```

### 3. 가상환경 활성화
```
source .venv/bin/activate     
```
### 4. 의존성 설치
```
pip install -r requirements.txt
```
### 5. FastAPI 실행
```bash
uvicorn app.main:app --reload
```
### 6. FastAPI Worker 실행
FastAPI API Server와 별도의 터미널에서 실행합니다.
```bash
python -m app.workers.rabbitmq_worker
```

# 6. 기술 스택
### Backend
- Python 3.12
- FastAPI
- Pydantic
- HTTPX
- Uvicorn

### LLM
- Ollama
- Base Model: `qwen3:4b-instruct-2507`
- Quantization: `Q4_K_M`

### API
- REST API
- SSE (Server-Sent Events) 스트리밍

# 7. 처리 흐름 
## 질의응답 처리 흐름
1. 사용자 질문을 입력받습니다.
2. 질문에서 법령명, 세목 및 핵심 법률 개념을 추출합니다.
3. 검색 조건을 생성하여 Spring Boot 검색 API를 호출합니다.
4. 반환된 법령·판례 후보를 질문과의 관련도에 따라 재정렬합니다.
5. 상위 검색 결과로 LLM 컨텍스트를 구성하고 작업 정보를 저장합니다.
6. `job_id`를 RabbitMQ의 `taxhelper.llm.jobs` 큐에 발행합니다.
7. Worker가 메시지를 가져와 작업 상태를 `PROCESSING`으로 변경합니다.
8. Ollama에 질문과 검색 근거를 전달하여 답변을 생성합니다.
9. 답변과 `COMPLETED` 상태를 Spring Boot를 통해 PostgreSQL에 저장합니다.
10. 저장이 완료된 후 RabbitMQ 메시지를 ack합니다.
11. 사용자는 작업 조회 API를 통해 상태와 완료된 답변을 확인합니다.
## Worker 장애 복구 흐름
RabbitMQ 메시지를 소비한 Worker가 비정상 종료되면 작업 상태가 PROCESSING에 남아 정상적으로 재처리되지 않는 문제가 있었습니다.
이를 해결하기 위해 다음 기능을 적용했습니다.

1. Worker가 메시지를 수신하면 Spring Boot에 작업 선점을 요청합니다.
2. Spring Boot는 DB 조건부 UPDATE로 작업 실행 권한을 확인하고, 선점에 성공하면 attemptId와 lease를 갱신합니다.
3. Worker는 작업 처리 중 heartbeat를 전송하여 lease를 갱신합니다.
4. Worker가 비정상 종료되어 heartbeat가 중단되고 lease가 만료되면 복구 대상이 됩니다.
5. 복구 과정에서 작업을 다시 처리할 수 있도록 메시지를 재발행합니다.
6. 이전 실행 회차의 Worker가 완료·실패·heartbeat 요청을 보내더라도 현재 attemptId와 일치하지 않으면 상태 변경을 허용하지 않습니다.

Worker 종료 및 메시지 중복 전달 등을 포함한 장애 복구 시나리오 13개를 검증했습니다.

# 8. 기술적 고민과 의사결정
### Spring Boot와 FastAPI 역할 분리
법령 데이터 관리와 AI 처리 로직은 사용하는 기술과 변경 주기가 다르다고 판단했습니다.<br>
Spring Boot는 법령·판례 데이터 수집, 관계형 데이터 저장 및 검색 API를 담당하고, FastAPI는 자연어 질문 분석, 검색 결과 재정렬 및 LLM 답변 생성을 담당하도록 역할을 분리했습니다.<br>
이를 통해 검색 데이터 관리와 AI 처리 로직을 독립적으로 수정하고 실험할 수 있도록 구성했습니다.

### Semaphore에서 RabbitMQ 기반 비동기 처리로 전환

로컬 Ollama의 동시 실행을 제한하기 위해 Semaphore를 적용했지만, 후속 요청이 HTTP 연결을 유지한 채 앞선 작업의 완료를 기다리면서 Spring Boot의 read timeout을 초과했습니다.

HTTP 요청과 LLM 실행을 분리하기 위해 API Server는 검색과 작업 등록 후 `job_id`를 RabbitMQ에 발행하고, 별도 Worker가 Ollama 호출과 결과 저장을 처리하도록 변경했습니다. 
로컬 Ollama의 처리 특성을 고려해 Worker 1개, `prefetch_count=1`, Semaphore 1을 유지했습니다.

이를 통해 LLM 처리시간 자체를 단축하지는 않았지만, 장시간 실행되는 LLM 작업이 HTTP 타임아웃으로 실패하지 않고 큐에서 대기한 뒤 처리되도록 구조를 변경했습니다.

> 전체 동시 요청 테스트와 측정 결과는 Spring Boot Backend README에서 확인할 수 있습니다.


### 검색 근거 기반 답변 생성
LLM이 일반 지식을 이용해 근거 없는 답변을 생성하지 않도록 검색된 법령과 판례만 사용하도록 시스템 프롬프트를 구성했습니다.<br>
질문과 직접 관련된 근거가 없는 경우에는 판단할 수 없음을 명시하도록 제한하여 답변의 근거 추적 가능성을 높였습니다.<br>

# 9. 검색 정책 개선 및 평가 
### 문제
사용자 질문과 관련된 법령을 검색하더라도, 답변에 필요한 조문이 상위 검색 결과에 포함되지 않는 경우가 있었습니다.

### 개선
검색 과정에서 법령명 제한 조건과 후보 검색 범위를 검토했습니다.

- 법령명 제한 조건 개선: 질문에서 추출한 법령명 중 실제 등록된 법령명만 검색 제한 조건으로 사용하도록 변경했습니다.
- 검색 후보 회수 정책 개선: 검색 후보가 누락되는 원인을 확인하기 위해 후보 조회 조건을 검토하고, 법령명 제한 정책과 조합하여 효과를 비교했습니다.

법령명 제한 조건 변경에서 검색 지표의 개선을 확인했으며, 후보 회수 정책을 함께 적용한 경우에는 추가적인 지표 개선이 나타나지 않았습니다.

### 검증
변경한 검색 정책의 효과를 확인하기 위해 고정된 39개 질문을 대상으로 기존 정책과 변경 정책을 비교했습니다.
<img width="758" height="240" alt="스크린샷 2026-12-17 오후 5 17 56" src="https://github.com/user-attachments/assets/e6107b86-3f8a-497d-9cc8-a8d471906f3f" />

### 결과 
변경 정책에서 Hit@5, Recall@5, MRR@5가 소폭 상승했으나, 답변에 필요한 근거가 상위 5개 결과에 모두 포함되는 비율인 Complete@5는 개선되지 않았습니다.

이번 평가는 검색 결과의 근거 회수 성능을 비교한 것으로, LLM이 생성한 최종 답변의 정확도를 측정한 결과는 아닙니다.

# 10. 트러블 슈팅 : 긴 검색 근거로 인한 Ollama 컨텍스트 초과
<img width="1366" height="298" alt="image" src="https://github.com/user-attachments/assets/9e3b1a79-f6f1-406c-b687-5ee27a092790" />

### 문제
법령과 판례 검색 결과가 길어지면 Ollama에서 exceed_context_size_error가 발생하고 답변 생성이 실패했습니다.
<img width="1366" height="298" alt="image" src="https://github.com/user-attachments/assets/81e69579-0e95-4296-b4d5-4be5997081b6" />

### 원인
검색 컨텍스트는 문자 수를 기준으로 제한했지만, Ollama의 컨텍스트 한도는 토큰 수를 기준으로 계산됩니다.<br> 
시스템 프롬프트, 사용자 질문, 법령 및 판례 근거를 모두 합친 토큰 수가 `num_ctx`를 초과하면 문자 수 제한을 통과했더라도 `exceed_context_size_error`가 발생하였습니다.
<img width="1307" height="39" alt="스크린샷 2026-07-22 오후 1 52 47" src="https://github.com/user-attachments/assets/6a4b037f-6910-4a7f-9601-e862bfd47f41" />

### 해결
- 법령 중심 경로에서 완전 단위와 구조 미확인 제한적 인용을 구분해 예산 안에서 선택
- 섹션 제목·상태 표시·보충 근거를 먼저 예약하고, 설정 한도와 3,000자 중 작은 값을 적용
- 조립된 컨텍스트를 payload 생성 단계에서 다시 자르지 않고, 한도 초과 입력은 호출 전에 거부
- 법령·판례·보충 근거 또는 상태 표시가 있는 구조화 입력은 컨텍스트 초과 시 부분 절단 재시도를 하지 않음
- 구조화되지 않은 과거 입력에 한해 기존 60% 축소·최소 1,000자·1회 재시도 유지

### 결과
고정 10문항의 서비스 입력 구성과 모의 외부 경계를 통한 비동기 Worker 전달에서 최종 payload까지 컨텍스트 문자열 동일성과 3,000자 이내 유지를 확인했습니다. 필수 법령 원문 보존은 7/10에서 9/10으로 증가했습니다. 상세 분류와 검증 범위는 3절에 기재했습니다.

판례 결과가 있는 경로에는 D 정책을 확대 적용하지 않았으며, 합성 응답으로 예산과 배치를 확인했습니다. 실제 Ollama 컨텍스트 초과 오류의 재현·복구, 실제 판례의 법적 충분성, 답변 정확도 및 토큰 한도 충족은 이번에 검증하지 않았습니다. 문자 예산 준수만으로 토큰 한도 충족을 보장하지 않습니다.
