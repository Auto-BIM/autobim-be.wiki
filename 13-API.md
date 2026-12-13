# 13. API

백엔드 Jobs API 0.4.0 요약입니다. 원본 계약은 [`docs/api.md`](https://github.com/Auto-BIM/autobim-be/blob/main/docs/api.md)와 [`docs/openapi.json`](https://github.com/Auto-BIM/autobim-be/blob/main/docs/openapi.json), 프론트 연동 방법은 [`docs/frontend-api-guide.md`](https://github.com/Auto-BIM/autobim-be/blob/main/docs/frontend-api-guide.md)입니다. 로컬 서버를 띄우면 `http://127.0.0.1:8000/docs`에서 바로 호출해 볼 수 있습니다.

## 엔드포인트

| 메서드 | 경로 | 성공 | 하는 일 |
|---|---|---|---|
| POST | `/api/jobs` | 202 `Job` | 평면도 업로드(`multipart/form-data`, 필드 `file`) → 작업 생성. 로그인하면 원본을 도면으로 보관 |
| GET | `/api/jobs/{job_id}` | 200 `Job` | 상태, Plan, 확인 필요 목록, 파일 URL |
| POST | `/api/jobs/{job_id}/supplement` | 202 `Job` | 보충 입력 → 재생성, `revision` +1 |
| GET | `/api/jobs/{job_id}/files/{kind}` | 200 파일 | `kind` = `dxf` · `glb` · `json` · `ifc` |
| POST | `/api/auth/signup` | 201 `User` | 가입 |
| POST | `/api/auth/login` | 200 `TokenResponse` | 로그인 → access token(JWT, 24시간, refresh 없음) |
| GET | `/api/auth/me` | 200 `User` | 로그인한 사용자 |
| GET | `/api/drawings` | 200 `Drawing[]` | 내 도면 목록(최신순) |
| GET | `/api/drawings/{drawing_id}` | 200 `Drawing` | 도면 하나 |
| GET | `/api/drawings/{drawing_id}/file` | 200 파일 | 원본 다운로드 |
| DELETE | `/api/drawings/{drawing_id}` | 204 | 도면, 원본, 그 도면으로 만든 작업 삭제 |
| POST | `/api/drawings/{drawing_id}/jobs` | 202 `Job` | 보관된 원본으로 다시 변환 |
| GET | `/health` | 200 | `status`, `wall_segmenter`, `opening_detector`, `model`(예: `seg-v1`, `fake`) |

입력 종류는 확장자로 판별합니다. `.dxf`면 DXF 경로, png·jpg·jpeg·bmp·tif·tiff·webp면 이미지 경로입니다.

## 작업 상태와 리비전

```
queued ──▶ running ──▶ succeeded
                  └──▶ failed
succeeded | failed(plan 있음) ──(supplement)──▶ queued (revision+1)
```

- `revision`: 요청된 최신 리비전. 생성 시 0, 보충 입력이 받아들여질 때마다 +1.
- `result_revision`: 지금 `plan`과 `files`가 속한 마지막 성공 리비전. 재생성 중이거나 실패해도 마지막 성공 결과를 유지합니다.
- 파일은 `result_revision`이 있으면 상태와 무관하게 받을 수 있고, 없으면 409 `not_ready`입니다.

## 보충 입력 (`SupplementRequest`)

```json
{
  "scale": { "building_width_mm": 16000 },
  "walls": [ { "id": "w4", "thickness": 150 } ],
  "openings": [ { "id": "o1", "width": 1000 } ],
  "remove": [ "w5", "o4" ],
  "add_walls": [ { "start": {"x": 1000, "y": 3500}, "end": {"x": 5000, "y": 3500} } ],
  "add_openings": [ { "type": "door", "wall_id": "w4", "position": 4000 } ],
  "resolved": [ "o3" ]
}
```

| 필드 | 뜻 |
|---|---|
| `scale` | 셋 중 정확히 하나: `mm_per_px`(이미지만), `building_width_mm`(가장 바깥 벽 중심선 사이 x 길이), `reference: {wall_id, length_mm}` |
| `walls` | 벽 수정: `thickness`, `height`, `kind`(`exterior`·`interior`·`unknown`). 위치는 못 바꾸므로 지우고 다시 추가 |
| `openings` | 개구부 수정: `type`, `wall_id`, `position`(벽 시작점 → 중심), `width`, `height`, `sill_height` |
| `remove` | 지울 ID. 벽을 지우면 붙은 개구부도 함께 지워지고 `Job.removed`로 알려 줌 |
| `add_walls` / `add_openings` | 추가. 생략한 치수는 기본값. 새 개구부는 이미 있는 벽에만 붙일 수 있음 |
| `resolved` | 확인 완료한 요소 ID(`"plan"` 가능) |

- 적용 순서: `walls` → `openings` → `remove` → `add_walls` → `add_openings` → `resolved`.
- 보충 입력은 누적됩니다. 축척은 최신 값 하나만 쓰고, 나머지는 들어온 순서대로 모두 적용합니다.
- 모든 객체는 정의되지 않은 필드가 있으면 422로 거부합니다.

## 업로드 제한

| 검사 | 응답 | 기본 상한 |
|---|---|---|
| 파일 크기 | 413 `file_too_large` | 30MB |
| 이미지 픽셀 수 | 413 `image_too_large` | 40,000,000 |
| 디코딩 불가 | 415 `unsupported_media_type` | |

## 로그인 규칙

- 가입: `username` 영문·숫자·`_` 4–32자(소문자로 저장), `password` 8자 이상, `name` 1–100자.
- `Authorization: Bearer <token>`. 토큰이 잘못되면 익명으로 넘기지 않고 401 `invalid_token`.
- **익명 작업**: 작업 ID를 아는 누구나 조회·보충·다운로드. 원본은 작업 TTL(72시간)과 함께 지워짐.
- **로그인 작업**: 소유자만 조회·보충·다운로드(남이면 404). 파일을 받을 때도 헤더가 필요하므로 `<a href>`·`<img src>` 대신 `fetch`로 받습니다.
- 서버에 `AUTOBIM_JWT_SECRET`이 없으면 로그인 관련 API는 503 `auth_disabled`, 익명 업로드는 그대로 동작합니다.

## 오류 형식

```json
{ "detail": { "code": "job_not_found", "message": "job 'abc' not found" } }
```

| code | HTTP | 의미 |
|---|---|---|
| `job_not_found` / `drawing_not_found` | 404 | ID 없음, 또는 남의 것 |
| `file_not_found` | 404 | 출력 파일이 저장소에 없음(예: IFC 생성만 실패) |
| `job_busy` | 409 | 처리 중인 작업에 보충 입력 |
| `no_plan` | 409 | 한 번도 성공하지 못한 작업에 보충 입력 |
| `not_ready` | 409 | 성공한 리비전이 없어 파일 없음 |
| `file_too_large` / `image_too_large` | 413 | 업로드 상한 초과 |
| `unsupported_media_type` | 415 | 이미지·DXF가 아니거나 디코딩 불가 |
| `unknown_element` | 400 | 보충 입력이 없는 ID를 참조 |
| `invalid_supplement` | 400 | 보충 결과가 스키마 위반, 또는 적용할 수 없는 축척 |
| `not_authenticated` / `invalid_token` / `invalid_credentials` | 401 | 헤더 없음 / 토큰 잘못됨 / 로그인 실패 |
| `username_taken` | 409 | 이미 쓰는 아이디 |
| `invalid_username` / `weak_password` / `invalid_name` | 422 | 가입 규칙 위반 |
| `auth_disabled` | 503 | 서버에 로그인 설정 없음 |

작업 자체가 실패하면 `Job.error.code`에 이유가 들어갑니다: `no_walls`(벽을 찾지 못함), `invalid_dxf`, `dxf_too_complex`(선분 10,000개 초과), `scale_unresolvable`, `unknown_element`, `invalid_supplement`, `internal_error` 등.

## 확인 필요 이유 (`review_items[].reason`)

`scale_estimated`(축척 추정), `low_confidence`(신뢰도 낮음), `unattached_opening`(벽에 안 닿는 개구부), `default_value_applied`(기본값 적용), `other`(설명 안 된 벽, 건물 밖으로 버린 벽, 평면 여러 개, 벽에서 멀어 버린 개구부 등. 메시지로 구분). 자세한 조건은 [[6. 도면 처리 과정|06-도면-처리-과정]].
