# Inko 통합 가이드

Inko는 정적 뷰어와 브라우저 SDK로 구성됩니다. SDK가 iframe을 만들고
`postMessage`로 PDF와 편집 상태를 전달합니다. 저장소·인증·권한·버전 번호·
append-only 정책·백업·보존은 호스트 앱이 구현하고 운영합니다.

## 설치와 정적 호스팅

```bash
npm install inko-pdf-sdk
```

패키지의 `viewer/` 디렉터리를 웹 서버의 정적 경로에 배치하고, 같은 패키지의
`sdk/inko-sdk.js`를 페이지에서 불러옵니다. 처음에는 같은 origin에 배치하는
구성이 가장 단순합니다.

```html
<div id="inko" style="width:100%;height:80vh"></div>
<script src="/assets/inko/sdk/inko-sdk.js"></script>
<script>
  const viewer = Inko.mount('#inko', {
    src: '/assets/inko/viewer/index.html',
    pdfUrl: '/documents/sample.pdf',
    fileName: 'sample.pdf',
    onSave(canvasData, ok, message) {
      if (!ok) throw new Error(message)
      fetch('/api/pdf-state/sample', {
        method: 'PUT',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ canvasData }),
      })
    },
  })
</script>
```

패키지 자체 예제는 패키지 루트를 정적 서버로 열고 `example/index.html`에
접속하면 실행할 수 있습니다. `file://` URL로 직접 열면 브라우저 보안 정책으로
PDF 로드가 차단될 수 있습니다.

## `Inko.mount(target, options)`

| 옵션 | 타입 | 설명 |
| --- | --- | --- |
| `src` | `string` | 필수. 호스팅한 `viewer/index.html` URL |
| `pdfUrl` | `string` | 초기 PDF URL. `pdfBase64`와 하나만 사용 |
| `pdfBase64` | `string` | 초기 PDF의 Base64 본문 |
| `fileName` | `string` | 표시할 파일명 |
| `readOnly` | `boolean` | 편집 UI와 편집 캔버스를 비활성화 |
| `initialCanvasData` | `string` | 앞서 저장한 편집 상태를 그대로 복원 |
| `width`, `height` | `string` | 생성되는 iframe 크기 |
| `iframeAttributes` | `object` | iframe에 추가할 속성 |
| `theme` | `object` | 색상·로고·CSS 변수 설정 |
| `tools` | `object` | 도구와 툴바 기능 설정 (`features.bookmarks`, `features.search`로 부가 UI 제어) |
| `locale` | `string` | `ko` 또는 `en` |
| `messages` | `object` | UI 문구의 키별 재정의 |
| `onReady` | `function` | SDK와 뷰어 연결 완료 |
| `onPdfLoaded` | `function` | PDF 로드 완료 |
| `onChange` | `function` | 편집 상태가 바뀔 때 `canvasData` 전달 |
| `onSave` | `function` | `save()` 결과 전달 |
| `onClose` | `function` | 뷰어가 닫기를 요청할 때 호출 |
| `onError` | `function` | SDK 오류 전달 |

`canvasData`는 SDK가 외부에 반환하는 불투명 문자열입니다. 내용을 직접 수정하지
말고 받은 값을 그대로 저장하고 복원하세요.

## 인스턴스 API

```javascript
viewer.loadPdfUrl(url, fileName?, canvasData?, readOnly?)
viewer.loadPdfBase64(base64, fileName?, canvasData?, readOnly?)
viewer.loadUserCanvasOverlay(entries)
viewer.save()
const pdfBytes = await viewer.exportPdf()
const flattened = await viewer.exportFlattenedPdf()
viewer.clear()
viewer.applyConfig(config)
viewer.getLastCanvasData()
viewer.destroy()
viewer.isReady()
viewer.iframe
```

## PDF 원문 텍스트·검색·네이티브 주석

- 읽기 전용 모드 또는 **내용 선택**(`contentSelect`) 도구에서는 PDF.js
  TextLayer를 통해 원문 텍스트를 선택하고 복사할 수 있습니다.
- `Ctrl+F`/`Cmd+F`는 전체 문서를 Unicode 리터럴로 검색합니다. 화면 밖 페이지도
  인덱싱하며 다음·이전 이동은 문서 끝에서 순환합니다.
- PDF 자체의 링크와 주석은 PDF.js AnnotationLayer로 표시합니다. 내부 목적지는
  가상화된 대상 페이지를 준비한 뒤 이동하고, 외부 링크는 PDF.js가 허용하는
  `http`·`https`·`ftp`·`mailto`·`tel` 스킴만 새 창으로 열며
  `noopener noreferrer`를 적용합니다.
- 편집 모드에서는 AcroForm 입력을 문서 단위 `annotationStorage`에 보존하므로
  화면 밖으로 언로드된 페이지를 다시 방문해도 현재 값이 유지됩니다. `readOnly`
  모드에서는 폼 입력 컨트롤을 제공하지 않습니다.

검색 UI는 다음처럼 숨길 수 있습니다.

```javascript
Inko.mount('#viewer', {
  src: '/inko/viewer/index.html',
  pdfUrl: '/files/manual.pdf',
  tools: { features: { search: false } },
})
```

## `canvasData` 저장과 PDF 바이너리 내보내기

세 경로는 목적과 가역성이 다릅니다.

| 경로 | 반환값 | 포함 범위 |
| --- | --- | --- |
| `save()` / `onSave` | 불투명 `canvasData` 문자열 | Inko Paper.js 그림·검토 상태. 다시 편집 가능 |
| `await exportPdf()` | `Promise<ArrayBuffer>` | PDF.js `saveDocument()` 결과. 현재 네이티브 AcroForm 값 포함 |
| `await exportFlattenedPdf()` | `Promise<{ pdfBytes, report }>` | AcroForm 저장본 + 모든 페이지의 Inko 그림을 PDF content로 평탄화. 다시 편집할 `canvasData`는 미포함 |

```javascript
const pdfBytes = await viewer.exportPdf()
await fetch('/api/documents/report.pdf', {
  method: 'PUT',
  headers: { 'content-type': 'application/pdf' },
  body: pdfBytes,
})
```

`exportPdf()`는 Inko의 펜·형광펜·텍스트·도형 `canvasData`를 PDF 페이지에
flatten하거나 합성하지 않습니다. 네이티브 양식 값과 Inko 편집 상태를 모두
보존하려면 호스트 앱이 PDF 바이트와 `canvasData`를 각각 저장해야 합니다.
요청은 SDK 내부 request ID로 응답과 짝지어지며, 뷰어가 파기되거나 응답 시간이
초과되면 Promise가 reject됩니다.

배포·전달용 PDF가 필요하면 다음처럼 평탄화 결과와 완전성 보고서를 함께 처리합니다.

```javascript
const { pdfBytes: deliveryPdf, report } = await viewer.exportFlattenedPdf()
if (report.hasFailures) {
  console.error('평탄화 누락', report.issues, report.omittedIssues)
  throw new Error('일부 편집 객체가 PDF에 반영되지 않았습니다')
}
await fetch('/api/documents/report-delivery.pdf', {
  method: 'PUT',
  headers: { 'content-type': 'application/pdf' },
  body: deliveryPdf,
})
```

평탄화 대상은 펜·형광펜·텍스트·사각형·원·선이며 가상화로 화면에서 내려간
페이지도 문서 정본 `canvasData`에서 처리합니다. `report.pages`와 `report.issues`는
페이지·항목 단위 처리 결과를 제공하고, 상세 오류가 1,000개를 넘으면
`issuesTruncated`와 `omittedIssues`로 생략 수를 알립니다. 지원하지 않거나 손상된
객체를 조용히 버리지 않습니다.

평탄화 PDF는 다른 PDF 뷰어에서 보이는 전달본이지 Inko 편집 상태 컨테이너가
아닙니다. 이어서 편집하려면 원본 PDF와 `canvasData`를 별도로 유지하세요. PDF
content rewrite가 발생하면 `report.rewroteDocument`가 `true`이며, 기존 CMS/PAdES
암호학적 서명은 보존되지 않습니다. Inko는 인증서 서명·검증·타임스탬프를
제공한다고 주장하지 않습니다.

`clear()`는 현재 페이지의 편집 상태만 지웁니다. 전체 문서를 초기화하려면 각
페이지에 대해 호스트 UI에서 명시적인 흐름을 제공하거나 새 빈 상태로 문서를
다시 여세요.

## 저장과 이어서 편집

```javascript
const saved = await fetch('/api/pdf-state/review-42').then((response) =>
  response.ok ? response.json() : null,
)

const viewer = Inko.mount('#inko', {
  src: '/assets/inko/viewer/index.html',
  pdfUrl: '/documents/report.pdf',
  initialCanvasData: saved?.canvasData,
  onChange(canvasData) {
    scheduleAutosave(canvasData)
  },
  onSave(canvasData, ok) {
    if (ok) persistState(canvasData)
  },
})
```

Inko는 상태를 반환하고 복원하지만 저장 요청의 인증·권한 확인, 동시 수정 정책,
버전 번호, 보존 기간과 장애 복구는 호스트 앱의 책임입니다.

## 책갈피 (PDF 내장 목차)

PDF 파일에 목차(outline) 정보가 들어 있으면 뷰어가 이를 읽어 책갈피 패널로
보여줍니다. 툴바의 책갈피 버튼은 **목차가 실제로 있는 문서에서만** 나타나므로,
목차가 없는 PDF에서 빈 패널이 열리는 일은 없습니다.

- 목차 항목을 누르면 해당 페이지로 이동합니다.
- 하위 항목이 있는 항목은 접고 펼칠 수 있습니다.
- 현재 보고 있는 페이지에 해당하는 항목이 강조됩니다.
- 대상을 해석할 수 없는 손상된 항목은 목록에 남되 이동이 비활성화됩니다.
- 외부 URL·액션 항목은 문서 구조에는 표시하지만, 호스트 경계를 넘는 이동을
  임의로 수행하지 않습니다.

목차는 PDF 파일에서 파생되는 읽기 전용 정보입니다. 호스트가 따로 전달하거나
저장할 값이 없고, `canvasData`에도 포함되지 않습니다.
목차 해석은 첫 페이지 표시와 `onPdfLoaded` 통지 뒤에 시작하고, pdf.js worker
왕복도 제한된 동시성으로 처리하므로 문서 열림 신호를 지연시키지 않습니다.

필요하면 툴바에서 숨길 수 있습니다.

```javascript
Inko.mount('#viewer', {
  src: '/inko/viewer/index.html',
  pdfUrl: '/files/manual.pdf',
  tools: { features: { bookmarks: false } },
});
```

## 검토본 레이어

저장된 다른 검토본을 읽기 전용 레이어로 겹쳐 표시할 수 있습니다.

```javascript
viewer.loadUserCanvasOverlay([
  {
    canvasId: 'review-17',
    userName: 'Reviewer A',
    canvasData: firstReview.canvasData,
    enabled: true,
  },
  {
    canvasId: 'review-18',
    userName: 'Reviewer B',
    canvasData: secondReview.canvasData,
    enabled: false,
  },
])
```

레이어 목록과 표시 여부는 UI 편의를 위한 값입니다. 사용자 신원과 열람 권한은
신뢰할 수 있는 서버에서 확인하세요.

## 버전 이력 선택

같은 문서의 시점별 저장본을 전달할 때 현재 편집 기준점 하나에
`isCurrent: true`를 지정하면 버전 이력 모드가 됩니다. 이 모드에서는 최신 항목이
처음부터 선택되고, 사용자는 한 번에 정확히 한 버전만 선택할 수 있습니다.

```javascript
const versions = await loadVersionsNewestFirst()

const viewer = Inko.mount('#inko', {
  src: '/assets/inko/viewer/index.html',
  pdfUrl: '/documents/report.pdf',
  initialCanvasData: versions[0]?.canvasData,
  onPdfLoaded() {
    viewer.loadUserCanvasOverlay(versions.map((version, index) => ({
      canvasId: String(version.id),
      userName: version.userName,
      canvasData: version.canvasData,
      registeredAt: version.createdAt,
      isCurrent: index === 0,
    })))
  },
})
```

`isCurrent`는 이력 패널의 선택 기준과 중복 렌더 제외 대상을 알리는 값입니다.
현재 편집 상태 자체는 `initialCanvasData` 또는 `loadPdfUrl`/`loadPdfBase64`의
`canvasData` 인자로 함께 복원해야 합니다. `isCurrent`를 넣지 않은 목록은 기존
검토본 레이어 모드로 유지되어 여러 항목을 동시에 켤 수 있습니다.

등록 시각은 `registeredAt`을 사용합니다. 이전 연동의 `regDt`도 읽기 호환으로
받지만 새 코드에서는 `registeredAt`으로 전환하세요.

## 배포 보안

- 운영 환경은 HTTPS를 사용합니다.
- 호스트 CSP의 `frame-src`에 뷰어 origin을 허용합니다.
- 다른 origin에 뷰어를 둘 때는 빌드 시 `VITE_ALLOWED_ORIGINS`에 호스트 origin을
  정확히 등록합니다.
- PDF는 뷰어와 같은 origin에서 제공합니다. 배포 뷰어의 CSP가 `connect-src 'self' blob:`라서
  PDF 서버에 CORS를 허용해도 다른 origin의 `pdfUrl`은 차단됩니다. 호스트 서버로 중계하거나,
  호스트 페이지에서 받아 `URL.createObjectURL(blob)` 주소를 `pdfUrl`로 넘깁니다.
- PDF URL과 Base64 입력 크기 제한을 호스트 API에서도 적용합니다.
- `readOnly`는 UI 설정입니다. 서버 권한 검사를 대신하지 않습니다.
- 비밀값이나 접근 토큰을 URL 또는 `canvasData`에 넣지 않습니다.

## 문제 확인

| 증상 | 확인할 항목 |
| --- | --- |
| iframe이 비어 있음 | `src`가 200을 반환하는지, CSP `frame-src`가 허용하는지 |
| `onReady`가 호출되지 않음 | 호스트와 뷰어 origin, `VITE_ALLOWED_ORIGINS` 설정 |
| PDF가 401/403 | PDF URL의 쿠키·서버 권한 정책 |
| 콘솔에 `connect-src` 위반 | PDF가 뷰어와 다른 origin에 있는지 |
| 자동 저장 호출이 너무 잦음 | `onChange`를 호스트 코드에서 debounce |
| 저장 후 복원이 안 됨 | `onSave`의 문자열을 변형 없이 `initialCanvasData`로 전달했는지 |

구조 설명은 [아키텍처](architecture.md), 메시지 흐름은
[데이터 흐름](data-flow.md)을 참고하세요.
