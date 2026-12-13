# Auto-BIM: 평면도 한 장에서 객체별 3D까지

평면도 이미지나 DXF를 올리면 벽·문·창을 찾아 **SketchUp에서 하나씩 고를 수 있는 3D**로 바꿔 주는 웹 서비스입니다. 팀 오토빔(AI 2분반 3조)이 2026-2학기 AI P-실무프로젝트로 만들었습니다.

[웹 서비스 열기](https://autobim-fe.vercel.app) · [시연 영상](https://www.youtube.com/watch?v=l4kCkuHbshQ) · [백엔드 코드](https://github.com/Auto-BIM/autobim-be) · [프론트엔드 코드](https://github.com/Auto-BIM/autobim-fe)

![LH 84형 공개 평면도(왼쪽)와 배포 서비스가 만든 3D(오른쪽)](https://raw.githubusercontent.com/wiki/Auto-BIM/autobim-be/images/lh84-input-3d.png)

*LH 84형 공개 평면도를 배포 서비스에 올린 결과: 13.1초, 벽 28 · 문 13 · 창 10. 출처: 한국토지주택공사(LH), [LH 공동주택 주력평면 BIM 라이브러리](https://www.lh.or.kr/menu.es?mid=a10402030000) 84형 단위세대평면도(공개 자료).*

## 도면이 3D가 되는 길

```mermaid
flowchart LR
  A["평면도 이미지"] --> S["seg-v1<br/>벽·문·창 분할"] --> R["인식 v1<br/>벽 중심선·개구부"] --> P["Plan<br/>(mm)"]
  D["DXF"] --> L["레이어·블록 규칙"] --> P
  P --> C{"확인 필요?"}
  C -- "사용자가 확인·수정<br/>(모델 재실행 없음)" --> P
  C --> O["GLB · IFC · DXF · JSON"]
```

이 프로젝트의 중심은 **Plan**입니다. 이미지와 DXF를 같은 mm 단위 중간 표현으로 모으기 때문에, 인식이 틀린 곳을 사용자가 고치면 모델을 다시 돌리지 않고 Plan만 고쳐 3D를 다시 만듭니다. 인식이 불확실한 곳은 몰래 고치지 않고 "확인 필요"로 보여 줍니다.

## 세 가지 숫자

- **0.90**: 벽 인식 IoU(목표 0.85). seg-v1을 tune 806장에서 잰 값이며, 체크포인트 선택에 쓴 세트라 처음 보는 도면의 성능은 아닙니다.
- **21초**: GPU 없는 무료 ARM 서버(OCI A1)에서 A3 원본 한 장을 처리하는 시간(목표 30초, 12/12건 성공).
- **129개**: SketchUp에서 편집·저장·재열기 후 형상이 유지된 객체 수. 실제 화면 조작 5개(합성 모델) + SDK 자동 검증 124개(정답 마스크 유래 도면).

가장 큰 약점도 숫자로 남겼습니다. 한 장에 평면이 여러 개면 정답 마스크를 넣어도 렌더 벽 IoU가 0.80에서 0.37로 떨어집니다. 자세한 것은 [[평가 방법과 결과|09-평가-방법과-결과]]와 [[한계와 향후 과제|11-한계와-향후-과제]]에 있습니다.

## 무엇을 찾으세요?

| 이런 분이라면 | 이 순서로 |
|---|---|
| 프로젝트를 처음 본다 | [배경과 목표](https://github.com/Auto-BIM/autobim-be/wiki/01-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B0%EA%B2%BD%EA%B3%BC-%EB%AA%A9%ED%91%9C) → [시스템 구조](https://github.com/Auto-BIM/autobim-be/wiki/04-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%A1%B0) → [평가 방법과 결과](https://github.com/Auto-BIM/autobim-be/wiki/09-%ED%8F%89%EA%B0%80-%EB%B0%A9%EB%B2%95%EA%B3%BC-%EA%B2%B0%EA%B3%BC) |
| 서비스를 직접 써 보고 싶다 | [사용법](https://github.com/Auto-BIM/autobim-be/wiki/02-%EC%82%AC%EC%9A%A9%EB%B2%95) → [출력 파일과 SketchUp](https://github.com/Auto-BIM/autobim-be/wiki/08-%EC%B6%9C%EB%A0%A5-%ED%8C%8C%EC%9D%BC%EA%B3%BC-SketchUp) |
| 코드를 돌리거나 고친다 | [설치와 실행](https://github.com/Auto-BIM/autobim-be/wiki/03-%EC%84%A4%EC%B9%98%EC%99%80-%EC%8B%A4%ED%96%89) → [도면 처리 과정](https://github.com/Auto-BIM/autobim-be/wiki/06-%EB%8F%84%EB%A9%B4-%EC%B2%98%EB%A6%AC-%EA%B3%BC%EC%A0%95) → [API](https://github.com/Auto-BIM/autobim-be/wiki/13-API) → [문제 해결과 FAQ](https://github.com/Auto-BIM/autobim-be/wiki/14-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0) |
| 모델과 데이터가 궁금하다 | [데이터셋과 인식 모델](https://github.com/Auto-BIM/autobim-be/wiki/05-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B%EA%B3%BC-%EC%9D%B8%EC%8B%9D-%EB%AA%A8%EB%8D%B8) |
| 화면 기능이 궁금하다 | [프론트엔드 화면](https://github.com/Auto-BIM/autobim-be/wiki/07-%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%ED%99%94%EB%A9%B4) |
| 어떻게 만들었는지 궁금하다 | [시행착오와 결정 기록](https://github.com/Auto-BIM/autobim-be/wiki/10-%EC%8B%9C%ED%96%89%EC%B0%A9%EC%98%A4%EC%99%80-%EA%B2%B0%EC%A0%95-%EA%B8%B0%EB%A1%9D) → [팀과 협업](https://github.com/Auto-BIM/autobim-be/wiki/12-%ED%8C%80%EA%B3%BC-%ED%98%91%EC%97%85) |

모르는 용어는 [[용어집|15-용어집]]에 있습니다. 전체 페이지 목록은 오른쪽 사이드바에 있습니다.

## 저장소

| 저장소 | 맡은 일 |
|---|---|
| [autobim-be](https://github.com/Auto-BIM/autobim-be) | 인식 후처리, DXF 입력, 3D·IFC·DXF 생성, Jobs API, 배포 (이 위키가 있는 곳) |
| [autobim-fe](https://github.com/Auto-BIM/autobim-fe) | 업로드, 3D·평면 보기, 확인·수정 화면, 위험 검토 |
| autobim-model (비공개) | 데이터셋, 학습, 평가. AI Hub 데이터로 학습한 가중치는 이용 조건을 확인하기 전까지 팀 서버에만 둡니다 |

---

문서 기준: 백엔드 `main` [`02cfba4`](https://github.com/Auto-BIM/autobim-be/commit/02cfba4)(API 0.4.0, 2026-12-10) · 프론트엔드 `main` [`ab60900`](https://github.com/Auto-BIM/autobim-fe/commit/ab60900)(2026-12-12) · 출처: 과제계획서(10/25), 최종 결과보고서, 최종 발표자료, 세 저장소의 문서와 PR · 수행 기간 2026.9.1 – 2026.12.21
