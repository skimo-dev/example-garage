# example-garage

OpenAPI 스펙 예제를 모아두는 저장소입니다. 현재는 **Animal API** — 동물 등록·조회 REST API 설계 문서가 포함되어 있습니다.

> 이 저장소는 API **구현체**가 아니라 **스펙(Spec) 예제**를 담고 있습니다.

## 목차

- [프로젝트 구조](#프로젝트-구조)
- [Animal API 개요](#animal-api-개요)
- [엔드포인트](#엔드포인트)
- [데이터 모델](#데이터-모델)
- [UI 힌트 규칙](#ui-힌트-규칙)
- [스펙 확인 방법](#스펙-확인-방법)
- [향후 확장 아이디어](#향후-확장-아이디어)

## 프로젝트 구조

```
example-garage/
└── example.json   # Animal API OpenAPI 3.0.3 스펙
```

## Animal API 개요

| 항목 | 내용 |
|------|------|
| 제목 | Animal API |
| 버전 | 1.0.0 |
| OpenAPI | 3.0.3 |
| 설명 | 보호·입양 동물 정보를 등록하고 조회하는 API |

## 엔드포인트

### `GET /animals` — 동물 목록 조회

선택적 쿼리 파라미터로 필터링할 수 있습니다.

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `species` | `AnimalSpecies` | 종류 필터 |
| `status` | `AnimalStatus` | 상태 필터 |

**응답 (200)**

```json
{
  "items": [
    {
      "id": 1,
      "name": "초코",
      "species": "DOG",
      "status": "HEALTHY",
      "birthDate": "2022-05-10",
      "isVaccinated": true,
      "createdAt": "2026-06-20T08:00:00Z"
    }
  ]
}
```

### `POST /animals` — 동물 등록

**요청 본문**

```json
{
  "name": "초코",
  "species": "DOG",
  "status": "PROTECTED",
  "birthDate": "2022-05-10",
  "isVaccinated": true
}
```

**응답 (201)** — 생성된 `Animal` 객체

## 데이터 모델

### AnimalSpecies (종류)

| 값 | 설명 |
|----|------|
| `DOG` | 개 |
| `CAT` | 고양이 |
| `RABBIT` | 토끼 |
| `BIRD` | 새 |
| `ETC` | 기타 |

### AnimalStatus (상태)

| 값 | 설명 |
|----|------|
| `HEALTHY` | 건강 |
| `TREATMENT` | 치료 중 |
| `ADOPTED` | 입양 완료 |
| `PROTECTED` | 보호 중 |

### CreateAnimalRequest (등록 요청)

| 필드 | 타입 | 필수 | UI 힌트 |
|------|------|:----:|---------|
| `name` | string | ✅ | input |
| `species` | AnimalSpecies | ✅ | select |
| `status` | AnimalStatus | ✅ | select |
| `birthDate` | date | ✅ | datePicker |
| `isVaccinated` | boolean | ✅ | checkbox |

### Animal (응답)

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | integer | 서버 생성 ID |
| `name` | string | 이름 |
| `species` | AnimalSpecies | 종류 |
| `status` | AnimalStatus | 상태 |
| `birthDate` | date | 생년월일 |
| `isVaccinated` | boolean | 예방접종 여부 |
| `createdAt` | date-time | 등록 시각 |

## UI 힌트 규칙

스키마 `description` 필드에 `UI: <컴포넌트>` 형식으로 프론트엔드 렌더링 힌트를 포함합니다.

| 힌트 | 의미 |
|------|------|
| `UI: input` | 텍스트 입력 |
| `UI: select` | 드롭다운 선택 |
| `UI: datePicker` | 날짜 선택 |
| `UI: checkbox` | 체크박스 |

이 패턴은 OpenAPI 스펙에서 폼 UI를 자동 생성할 때 활용할 수 있습니다.

## 스펙 확인 방법

### Swagger Editor (온라인)

1. [Swagger Editor](https://editor.swagger.io/) 접속
2. `example.json` 내용을 붙여넣기
3. 우측 패널에서 API 문서 미리보기 확인

### Redocly CLI (로컬)

```bash
npx @redocly/cli preview-docs example.json
```

### openapi-generator (클라이언트/서버 코드 생성)

```bash
# TypeScript fetch 클라이언트 예시
npx @openapitools/openapi-generator-cli generate \
  -i example.json \
  -g typescript-fetch \
  -o ./generated/client
```

## 향후 확장 아이디어

- `GET /animals/{id}` — 단건 조회
- `PATCH /animals/{id}` — 정보 수정
- `DELETE /animals/{id}` — 삭제
- 목록 API 페이지네이션 (`limit`, `offset`)
- 에러 응답 스키마 (400, 404, 500)
- `servers` 섹션 및 인증 정의

## 라이선스

별도 라이선스 파일이 없습니다. 사용 시 저장소 소유자 정책을 확인하세요.
