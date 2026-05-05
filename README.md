# Confluence Export Desktop

**제품 기준:** `confluence-markdown-exporter==4.1.1`을 위한 백그라운드 스케줄링 기능이 포함된 Windows GUI 작업 실행기 (Job Runner)

Confluence Export Desktop은 일반 Windows 사용자가 PC에 Python을 별도로 설치하지 않고도 반복 가능한 Confluence 내보내기 작업을 저장하고 실행할 수 있게 해주는 앱입니다. 이 앱은 작업 설정을 저장하고, Windows 자격 증명 관리자(Credential Manager)에 API 토큰을 안전하게 보관하며, 실행 시 CME 설정을 빌드하고 실행 이력 및 로그를 기록합니다. 실제 Confluence 탐색, 마크다운 변환, 첨부 파일 처리, 변경 사항 건너뛰기/정리 및 잠금 파일(lockfile) 동작은 CME 엔진이 담당합니다.

## 앱의 역할 (What The App Owns)

- `연결`, `작업`, `작업 설정` 사이드바 섹션이 포함된 PySide6 Windows GUI.
- 로그인/로그아웃, 작업 관리, 수동 실행 및 예약 실행에 대한 GUI 액션.
- `%APPDATA%\ConfluenceExportDesktop\app` 아래에 작업 설정 저장.
- Windows 자격 증명 관리자를 통한 토큰 저장.
- CME 설정 생성 및 고급 JSON 병합(Merge).
- 미리보기(Preview)/드라이 런(Dry Run)은 엔진/개발자 검증 경로로 유지하며 최종 사용자 GUI 액션으로는 노출하지 않음.
- CME 어댑터를 통한 '지금 내보내기(Export Now)' 실행.
- 사전 설정된 스케줄 구성 및 트레이/백그라운드 스케줄러 런타임.
- 대상 워크스페이스 내의 실행 이력 및 로그 기록.
- GUI 앱을 위한 PyInstaller onedir 패키징. (개발자용 CLI 소스 및 선택적 CLI 패키징은 자동화/라이브 스모크용으로 유지되나, 기본 사용자 빌드는 GUI 전용임).
- 릴리스 배포를 위한 Inno Setup 설치 프로그램 패키징 (단일 `Setup.exe`).

## CME의 역할 (What CME Owns)

- Confluence 페이지/페이지 트리/공간/조직 탐색.
- 마크다운 변환 정확도(Fidelity).
- 첨부 파일 내보내기 및 링크 경로 재작성.
- 변경되지 않은 항목 건너뛰기 동작.
- 오래된 파일 정리.
- `confluence-lock.json` 관리.
- 설정 시 Jira 정보 보완(Enrichment).
