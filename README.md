# AI 협업 현황 (3안 비교)

피클·제미나이·뮤즈(+챗GPT) 사이의 AI 협업 진행 상황을 한 화면에서 보는 개인 대시보드.
제미나이·뮤즈·피클이 같은 요구사항으로 각자 만든 3안을 비교할 수 있게 함께 배포한다.

- 라이브: https://newrangx.github.io/ai-collab-dashboard/
- 3안 비교 런처: `index.html`
- 제미나이 안: `gemini.html` — 고밀도 관제 리스트 (표형 1열, 행 단위 PM·전파)
- 뮤즈 안: `muse.html` — 협업 릴레이 보드 (가로 릴레이 트랙 + 지금 바통)
- 피클 안: `pickle.html` — 카드 보드 (PC 3열 그리드, 카드에서 PM·전파)

## 구조

```
index.html           3안 비교 런처 (3안 카드 + 비교표 + 현재 건수)
gemini.html          제미나이 안
muse.html            뮤즈 안
pickle.html          피클 안
data/collabs.json    세 안이 함께 읽는 공통 데이터
.nojekyll            GitHub Pages Jekyll 처리 비활성
```

## 데이터 (`data/collabs.json`)

세 안 모두 같은 파일 하나를 읽는다. 민감한 본문(대화 원문·초안)은 비공개 구글 드라이브
`20 AI 에이전트 > 05 AI 협업·대화기록`에 두고, 여기에는 진행 상태·요약·드라이브 링크만 적는다.

```jsonc
{
  "driveFolderUrl": "https://drive.google.com/drive/folders/1EahBHQln0BkfgKE0NZrCEsX5JezoTnXZ",
  "driveFolderName": "20 AI 에이전트 > 05 AI 협업·대화기록",
  "updatedAt": "2026-12-16",
  "collabs": [
    {
      "id": "nyurang-market-insight-v2",
      "title": "뉴랑마켓 인사이트 v2 정기 협업",
      "tag": "뉴랑마켓",              // 글반장 | 뉴랑마켓 | 뉴랑 디자인 | 취업 | SNS·블로그
      "status": "진행 중",            // 진행 중 | 대기·예정 | 완료
      "date": "2026-12-16~",
      "pm": "제미나이 PM",            // 피클 PM | 제미나이 PM | 뮤즈 PM
      "stage": "제미나이·뮤즈 월·수·금 07:00 드라이브 저장 → 피클 07:30 취합 및 대시보드 반영",
      "summary": "카드/행에 보이는 한두 줄 요약",
      "detail": "드로어에 보이는 상세 진행 내용 (누가 무엇을 했고 무엇이 남았는지)",
      "next": "다음 할 일 한 줄",
      "steps": [
        { "who": "제미나이·뮤즈", "what": "월·수·금 07:00 조사·저장", "state": "current" },
        { "who": "피클", "what": "07:30 취합", "state": "todo" }
      ],
      "log": [
        { "when": "2026-12-16", "who": "한성", "text": "등록 메모" }
      ],
      "driveUrl": "https://drive.google.com/drive/folders/1EahBHQln0BkfgKE0NZrCEsX5JezoTnXZ"
    }
  ]
}
```

- `state`: `done` | `current` | `todo` — 뮤즈·피클 안의 스텝 트랙/릴레이에 사용. 제미나이 안은 `stage` 문자열을 표시.
- 상태 코드가 영문(`run`/`wait`/`done`)인 옛 데이터도 세 안의 로더가 모두 받아 준다.
- 항목을 추가할 때는 `collabs` 배열에 같은 모양의 객체를 하나 더 넣는다. 세 안 모두 자동 반영된다.
- 각 안의 PM 변경·새 협업 요청은 브라우저(localStorage)에만 저장되는 미리보기 편집이다. 영구 반영은 이 파일을 고친다.

## 운영 원칙 (프롬프트에 내장)

무거운 조사·초안·반박 작업은 제미나이·뮤즈가 `05 AI 협업·대화기록` 드라이브 폴더에 업로드하고,
피클은 완료된 파일만 읽어 최종 검수·배포를 맡는다 (피클 사용량 절약 최우선).
각 전파 버튼은 이 원칙과 현재 PM·진행 단계·드라이브 링크·협업 맥락을 담은 프롬프트를 클립보드에 복사한다.

## 배포

GitHub 저장소 `newrangx/ai-collab-dashboard` (Public) → GitHub Pages `main / (root)`.
정적 파일만 있으므로 별도 빌드는 없다.
