# PaperCanvas

- 프로젝트 디자인 시스템을 따른다. 필기 입력은 `PDFPencilInputGestureRecognizer`, 렌더링은 화면 좌표계의 `PDFInkRenderView`를 기준으로 최소 변경한다. 둘 다 `PaperCanvas/Features/PDFViewer/`에 있다.
- 페이지별 `PDFInkPageRenderView` 구조로 되돌리지 않는다. `PKCanvasView`나 PDFKit 페이지 오버레이를 재도입하려면 명시적 승인과 실제 iPad 검증 계획이 필요하다.
- main 동기화 전 충돌과 다른 세션의 변경을 확인한다. 타인의 변경을 커밋하거나 숨기지 않는다. 푸시·동기화 결과는 한 줄로 보고한다.
