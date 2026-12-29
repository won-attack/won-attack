# RAG 기술 노트 — 데이터 구축과 근거 검색 검증

이 문서는 해커톤 시연 데이터 스냅샷과 현재 저장소의 검색 구현을 설명한다. 최신 투자정보나 실제 서비스 운영 성능을 보장하지 않는다. 시스템 전체 그림은 [README](../README.md#아키텍처)를 참고한다.

## 기여 범위와 구현 근거

| 단계 | 이채원(@cheiwonlee) 담당 작업 | 관련 코드·기록 |
|---|---|---|
| 공식 근거 데이터 구축 | 기업 5곳, 공시·IR 기반 근거 문장 48개, 회사명 별칭, 출처·기간 등 메타데이터 | [build_data.py](../data/build_data.py), [disclosures.json](../data/disclosures.json), [companies.json](../data/companies.json), [DART 수집](../data/tools/fetch_dart.py), [PR #1](https://github.com/won-attack/won-attack/pull/1), [PR #3](https://github.com/won-attack/won-attack/pull/3) |
| 시연 시나리오 | 3편의 대본 및 9개 기대 판정 설계(검색 대상 7개) | [transcripts.json](../data/transcripts.json), [expected_results.json](../data/expected_results.json), [PR #2](https://github.com/won-attack/won-attack/pull/2), [PR #4](https://github.com/won-attack/won-attack/pull/4) |
| 적재·검색 신뢰성 | 데이터 적재와 점검 분리, 실제 임베딩 검색 확인, 회사별·기간별 검색 규칙의 Python 기준 구현 | [init_db.py](../data/init_db.py), [check_db.py](../data/check_db.py), [PR #6](https://github.com/won-attack/won-attack/pull/6), [PR #7](https://github.com/won-attack/won-attack/pull/7), [PR #9](https://github.com/won-attack/won-attack/pull/9) |
| 재현성 | 로컬 실행 흐름 · 문서 · 스크립트 | [start-demo.sh](../start-demo.sh), [start-demo.bat](../start-demo.bat), [CI](../.github/workflows/ci.yml), [PR #8](https://github.com/won-attack/won-attack/pull/8), [PR #10](https://github.com/won-attack/won-attack/pull/10), [PR #11](https://github.com/won-attack/won-attack/pull/11), [PR #12](https://github.com/won-attack/won-attack/pull/12) |

Spring Boot의 주장 추출, Java 벡터 검색 및 LLM 판정, React 리포트, 시연 영상 제작은 팀 구현 영역이다. Java 검색 서비스는 Python 기준 규칙과 동일한 회사·기간 필터 흐름을 따른다. 본인 기여와 팀 구현을 구분하여 설명한다.

## 왜 이 구조인가

아래 선정 근거는 현재 구성과 해커톤 제약을 바탕으로 정리한 기술적 판단이다. 당시 별도 후보군 벤치마크나 정량 비교가 확인된 것은 아니다.

| 선택 | 설계상의 이점 | 트레이드오프 |
|---|---|---|
| ChromaDB 로컬 서버 | 별도 DB 운영·클라우드 배포 없이 문서, 벡터, 메타데이터를 함께 저장. Python 적재·검색 점검과 Java HTTP 검색에서 동일 컬렉션 활용 | 운영 환경의 인증·백업·동시성·수평 확장 설계와 대량 적재 시험은 별도 필요 |
| OpenAI `text-embedding-3-small` (기본 1536차원) | API로 문장 벡터를 생성해 로컬 모델 설치 없이 적재·검색을 일관되게 실행. 한국어 표현 차이를 의미 검색으로 다루고, 시연 규모에서 비용과 지연을 고려할 수 있음 | 외부 API 키, 네트워크, 비용, 모델 변경 시 재임베딩 필요. 한국어 금융 도메인에서 다른 모델보다 우수함을 측정하지 않음 |
| cosine, 기본 Top 3 | 반환하는 근거 수와 LLM 문맥 크기를 제한. 회사·기간 필터로 동명이인·다른 분기 수치 혼입 방지 | Top K가 작으면 복합 주장 일부 근거 누락 가능. 유사도 값은 사실 여부나 신뢰도 확률이 아님 |
| 문장 단위 근거 + 메타데이터 | 원문 링크와 회사·기간을 유지하고, 공시 전체를 그대로 모델에 보내는 대신 검증에 필요한 근거 문장 단위로 비교 | 정제 과정에서 단위·연결/별도·잠정/확정·정정 공시 맥락을 잃지 않도록 데이터 검수 필요 |
| 검색과 판정·개인화 분리 | 근거 검색을 LLM 판정과 독립 시험할 수 있고, 사용자 계좌 없이도 검증 가능 | 검색 적중이 사실 판정의 정답을 보장하지 않고, LLM 재호출 시 문구·판정 변동 가능 |

기본 임베딩 컬렉션은 `disclosures`이다. `EMBEDDING_PROVIDER=ollama` 및 `OLLAMA_EMBEDDING_MODEL=embeddinggemma`를 선택하면 기본 컬렉션은 `disclosures_ollama`로 분리된다. 저장·검색 양쪽의 모델과 공급자가 같아야 하며, 변경 시 새 컬렉션 또는 명시적 재적재가 필요하다. `LLM_PROVIDER`는 주장 추출·판정·개인화를 담당하는 대화 모델 설정과 구분된다. 상세 설정은 [데이터 README](../data/README.md)를 참고한다.

## 데이터 구성

총 **48개 근거 문장**(공시 원문 48건이라는 뜻은 아님). DART 공시 및 회사 공식 발표 자료를 문장화하여 저장한다.

| 삼성전자 | SK하이닉스 | 현대자동차 | 네이버 | 카카오 | 합계 |
|---:|---:|---:|---:|---:|---:|
| 26 | 7 | 8 | 4 | 3 | 48 |

`data/disclosures.json`에 있는 실제 레코드 `hynix_008`의 일부 필드를 발췌했다(나머지 필드 생략).

```json
{
  "id": "hynix_008",
  "document": "SK하이닉스는 2026년 3분기 경영실적을 2026년 10월 28일 09:00 기업설명회(컨퍼런스콜)에서 발표한다고 공시했다. 그 전까지 3분기 공식 실적은 없으며, 증권사 전망치는 확정 실적이 아니다.",
  "metadata": {
    "company": "SK하이닉스",
    "company_code": "00164779",
    "stock_code": "000660",
    "period": "2026-Q3",
    "published_at": "2026-10-14",
    "document_type": "DART 공시",
    "metric": "NOTICE",
    "value": 0,
    "has_value": false,
    "source_title": "SK하이닉스 기업설명회(IR)개최(안내공시) — 2026년 3분기 경영실적 발표",
    "source_url": "https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261014800385",
    "filing_id": "20261014800385"
  }
}
```

- `id`: 검색 결과·기대 근거 대조의 키.
- `company`, `period`: ChromaDB 필터에 실제 사용되는 필드.
- `published_at`, `source_url`, `filing_id`: 출처와 공시 시점 추적용. 현재 검색은 게시일 기준 컷오프 필터를 적용하지 않는다.
- `metric`, `value`, `has_value`, `unit`, `basis`, `segment`, `is_preliminary`: 수치·단위·기준 및 데이터 검수용. `has_value=false`의 0은 실적 0원이 아니다.
- 적재 시 `source_title`을 `title`로도 복사한다. 원문·메타데이터·임베딩을 같은 ID로 upsert한다.
- `financial_facts.json`은 데이터 검수용이다. 현재 Java 판정은 이를 이용한 결정론적 산술 비교가 아니라, 검색된 문장과 기간을 LLM에 제공하는 방식이다.

## 검색 흐름 및 필터

Python [check_db.py](../data/check_db.py)의 `search()`와 Java [ChromaRagService](../backend/won-check-backend/src/main/java/com/woncheck/woncheckbackend/service/ChromaRagService.java), [VerificationService](../backend/won-check-backend/src/main/java/com/woncheck/woncheckbackend/service/VerificationService.java)의 코드를 기준으로 정리한다.

1. [ClaimService](../backend/won-check-backend/src/main/java/com/woncheck/woncheckbackend/service/ClaimService.java)에서 영상 게시일 문맥으로 최대 3개 주장을 추출하고 회사·기간을 정규화한다. 미래 예측은 검색을 거치지 않고 `PREDICTION`으로 처리한다.
2. 회사별로 주장 임베딩을 생성하고 기간이 있으면 `company + period` 조건을 적용한다.
3. 해당 기간 결과가 없으면 **같은 회사**만 대상으로 재검색한다. 기간이 없는 주장도 회사 범위 안에서 검색한다.
4. 분기 범위(`2026-Q1~Q3`)의 경우 각 분기 1건씩 취합한다. 일부 분기만 검색되어도 반환되며, 모든 분기 결과가 없을 때만 회사 필터로 폴백한다.
5. 여러 기업 주장은 기업별 검색 후 ID로 중복을 제거한다. 기본 단일 기간 Top 3는 회사별 최대 3건이며, 전체 결과가 3건으로 제한되는 것은 아니다.
6. 검색된 문장과 기간을 LLM에 제공해 `SUPPORTED`, `CONTRADICTED`, `INSUFFICIENT_EVIDENCE` 중 하나로 판정한다. 회사 미식별 또는 근거 없음은 `INSUFFICIENT_EVIDENCE` + 빈 출처로 처리한다. 검색 근거는 있으나 주장 확인이 불가능하면 `INSUFFICIENT_EVIDENCE`와 출처가 함께 반환될 수 있다.

### 사례 A — 검색 성공, 주장 불일치

입력: SK하이닉스의 2026년 2분기 매출은 80조 원을 돌파했다.

실제 필터 구조는 다음과 같다.

```json
{
  "$and": [
    {"company": "SK하이닉스"},
    {"period": "2026-Q2"}
  ]
}
```

저장된 48문장을 정적으로 대조한 결과, 회사 조건은 7개, 회사와 기간 조건은 2개(`hynix_005`, `hynix_006`)에 해당한다. 이는 필터 후보 집합이며 새로 측정한 벡터 거리나 순위가 아니다.

| 기대 근거 ID | 레코드의 내용 |
|---|---|
| `hynix_005` | 연결 매출 79조 3,187억 원, 영업이익 60조 5,426억 원(잠정), 이익률 약 76.3% |
| `hynix_006` | 전년 동기·직전 분기 대비 증감률 |

`hynix_005`를 Top 3 안에서 찾는 것이 검색 기대 결과이며, 매출 80조 원을 돌파하지 않았으므로 시연 기대 판정은 **불일치(CONTRADICTED)** 다.

```bash
python data/check_db.py --server --query "SK하이닉스의 2026년 2분기 매출은 80조 원을 돌파했다" --company SK하이닉스 --period 2026-Q2
```

실행하면 실제 반환 ID·cosine distance·문장·출처 URL을 확인할 수 있다. 이 문서에는 재실행하지 않은 거리나 로그를 넣지 않았다.

### 사례 B — 검색 성공, 근거 부족

입력: SK하이닉스의 2026년 3분기 영업이익은 77조 원으로 확정됐다.

같은 회사의 3분기 필터 후보는 `hynix_008` 한 건이며, 이는 실적 발표 일정 안내공시다. 영상 게시일(2026-10-21) 당시 시연 스냅샷에 공식 실적 수치가 없다는 맥락을 보여 준다. 따라서 기대 판정은 **근거 부족(INSUFFICIENT_EVIDENCE)** 이다. 현재 시점의 실적이 미발표라는 의미는 아니다.

### 사례 C — 검색 실패 및 경계 상황

아래는 코드와 데이터에서 도출한 재현 기대 동작이며 신규 실측 로그가 아니다.

| 조건 | 현재 구현의 검색 기대 동작 | 판정 시 주의 |
|---|---|---|
| SK하이닉스, `2024-Q4`(코퍼스에 없음) | 회사+기간 결과 0건 → 회사 조건으로 Top 3 재검색 | 다른 분기의 숫자를 요청 기간의 확정 근거로 쓰면 안 됨 |
| 미등록 기업 또는 회사명 미식별 | 해당 기업 검색 결과 없음 또는 Java 검증 단계에서 검색 생략 | 근거 부족, 빈 출처 |
| 삼성전자 `2026-Q1~Q3` | 분기별 최대 1건 검색 | 일부 분기 누락 여부를 별도로 확인해야 함 |
| 주가 두 배 등 미래 전망 | `PREDICTION`은 검색하지 않음 | 사실 검증과 예측 구분 |

Java의 [ChromaRagServiceTest](../backend/won-check-backend/src/test/java/com/woncheck/woncheckbackend/service/ChromaRagServiceTest.java)에 회사·기간 필터, 폴백, 분기별 검색, 회사 미식별, mock 경로 테스트가 있다.

## 검색 검증 7건 — 기대 결과

출처: [expected_results.json](../data/expected_results.json) 및 [disclosures.json](../data/disclosures.json). 현재 데이터의 기대 결과이며 새 API 응답 캡처가 아니다.

| 영상 / 기간 | 주장 | 기대 근거 ID | 기대 판정·근거 |
|---|---|---|---|
| S1 삼성전자 / 2026-Q3 | 영업이익 107조 초과 | `samsung_024` | SUPPORTED — 잠정 107.4조 |
| S1 삼성전자 / 2026-Q3 | 매출 200조 돌파 | `samsung_024` | CONTRADICTED — 잠정 195조 |
| S2 SK하이닉스 / 2026-Q2 | 영업이익 60조 초과·이익률 76% | `hynix_005` | SUPPORTED — 60조 5,426억·76.3% |
| S2 SK하이닉스 / 2026-Q2 | 매출 80조 돌파 | `hynix_005` | CONTRADICTED — 79조 3,187억 |
| S2 SK하이닉스 / 2026-Q3 | 영업이익 77조 확정 | `hynix_008` | INSUFFICIENT_EVIDENCE — 발표 일정만 확인 |
| S3 현대자동차 / 2026-Q1 | 영업이익 전년 동기 대비 30% 초과 감소 | `hyundai_004`, `hyundai_005` | SUPPORTED — 30.8% 감소(직접 근거 004), 관세 맥락(005) |
| S3 현대자동차 / 2026-Q2 | 영업 적자 | `hyundai_006` | CONTRADICTED — 2조 8,509억 흑자 |

미래 전망 2건(삼성전자 주가 두 배, 현대자동차 내년 이익 절반)은 기대 근거 목록이 비어 있어 `check_db.py`에서 제외한다. 위 표의 기대 판정은 검색 평가 스크립트가 채점하지 않는다.

**기존 실임베딩 기록:** [2026-10-27 데이터 README](../data/README.md), [PR #6](https://github.com/won-attack/won-attack/pull/6)에 기대 근거 적중 7/7(모두 1순위), 회사 혼입 0건으로 기록되어 있다. 검색 적중은 각 주장별 해당 회사의 기대 ID 중 하나 이상이 결과 안에 포함될 때 성공이다. 기대 ID 전체가 포함되어야 한다는 시험이나 판정 정확도 검증이 아니다. 또한 이 7건의 회사·기간 후보 집합은 모두 1~3문장으로 Top 3를 초과하지 않으므로, 더 다양한 후보가 있는 상황에서의 의미 검색 랭킹 품질을 보여 주지는 못한다.

### 직접 재현

루트에서 OpenAI 임베딩 설정과 유효한 API 키를 사용하고, 기존 서버를 종료한 상태에서 실행한다. `--reset`은 기존 컬렉션을 삭제하므로 재적재를 의도할 때만 사용한다.

```bash
pip install -r data/requirements.txt
python data/init_db.py --reset
python data/check_db.py --strict
```

서버를 사용하는 경우 `chroma run --path data/chroma_db --port 8000`으로 실행 후:

```bash
python data/check_db.py --server --strict
```

현재 CI는 키 없이 해시 벡터를 사용해 재생성·적재·필터·검색 경로만 확인한다. 실임베딩 유사도 품질을 측정하지 않는다. 별도 로컬 테스트 DB 또는 초기화가 허용된 개발 DB에서 실행한다.

```bash
python data/build_data.py
git diff --exit-code -- data/
python data/init_db.py --fake --reset
python data/check_db.py --fake --strict
```

fake 적재 이후 실제 임베딩을 사용하려면 다시 적재해야 한다. 자동 시연 실행 스크립트는 `--strict` 없이 점검하므로, 적중 7/7·혼입 0건 여부까지 반드시 검증하려면 위 strict 명령을 별도로 실행한다.

## 시연 화면 및 GIF 기록

입력 영상은 저장소 내 [video/out](../video/out/)의 실제 시연용 MP4 및 썸네일을 활용한다. 화면 재현은 [frontend 실행 안내](../frontend/README.md)를 따른다.

1. 시연 시작 스크립트로 로컬 ChromaDB·백엔드·프론트를 구동하고 strict 점검을 통과한다.
2. `http://localhost:5173/?demo_user=demo_user_01`에서 SK하이닉스 S2 영상 → 공유 → WON MTS → 검증 리포트를 연다.
3. 판정 카드와 실제 근거 링크가 표시되는지 확인하고, 시연 계정을 `demo_user_02`로 변경해 위험 설명의 차이를 비교한다.
4. 공유 시트 및 리포트의 화면을 각각 캡처하고, 위 흐름을 10~20초 정도 녹화한다. `VITE_USE_MOCK=false`, `WONCHECK_MODE=live`, 모델 설정, 캡처 날짜를 함께 기록한다. 실제 사용자 정보 및 키는 노출하지 않는다.
5. 녹화 MP4가 있다면 예시 명령으로 GIF 변환이 가능하다.

```bash
ffmpeg -i demo-recording.mp4 -vf "fps=10,scale=720:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 won-attack-demo.gif
```

현재 저장소에는 입력 영상의 MP4·썸네일은 있지만 이 문서 작성 시점에 확인된 실제 서비스 실행 캡처/GIF는 없다. 위 절차로 촬영 후 README에 연결한다. mock 화면을 촬영할 때는 mock이라고 별도 표기한다.

## 한계와 개선 우선순위

| 현재 한계 | 개선 방향 | 검증 방법 |
|---|---|---|
| 5개 기업·48문장, 후보 수가 작은 시연 데이터 | DART OpenAPI 주기 수집, 기업 범위 확장, 정정 공시·최신 버전 관리 | 기업·기간별 커버리지, 과거/최신 공시 충돌 테스트 |
| 영상 게시일 이후 공시를 검색할 수 있음, 다른 기간으로 폴백 가능 | `published_at <= video.published_at` 시점 필터, 기간 불일치 표시 및 부족 판정 강화 | 미래 공시 누출·미등록 기간·일부 분기 누락 테스트 |
| 임베딩 결과에 대한 정확한 랭킹 비교 없음 | 동일 기업·기간에 더 많은 hard negative를 추가하고 lexical + vector, reranking, 모델별 비교 | Recall@K, MRR, 회사 혼입률 및 지연 측정 |
| LLM의 수치·단위·잠정/확정 이해에 의존 | 구조화 재무 수치 검증 및 출처 일치, 잠정/확정 데이터 필드 품질 검수 | 경계값·단위·연결/별도·정정 공시 및 근거 미비 케이스 |
| 7건은 검색 평가일 뿐 E2E 판정 검증 아님 | 검색과 별도로 기대 판정 9건 및 새로운 실제 영상 레이블 평가, 사용자별 판정 분리 검증 | 판정별 precision/recall, 근거 없는 주장 거절률, 개인화 독립성 |
| 로컬 데모·외부 API 의존 | 캐시, 타임아웃/재시도, 권한 제어, 데이터 최소화, 비용·지연 관측 | 외부 API 실패·동일 요청·동시 요청·비밀 값 누출 방지 테스트 |
