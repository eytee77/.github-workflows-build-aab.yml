# MICRO INVASION — 원클릭 클라우드 빌드 패키지 (.aab 자동 생성)

Android Studio 설치 없이 **GitHub**에 업로드하기만 하면 Google Play Console용 `.aab` 파일과 서명 키(`.jks`)가 자동으로 빌드됩니다.

---

## 사용 방법 (3분 완료)

### 1단계: GitHub 새 저장소(Repository) 만들기
1. [GitHub](https://github.com)에 로그인한 뒤 우측 상단 **+** → **New repository**를 클릭합니다.
2. 저장소 이름(예: `micro-invasion`)을 입력하고 **Private(비공개)**을 선택한 뒤 **Create repository**를 누릅니다.

### 2단계: 압축 파일 내용 업로드하기
1. 이 ZIP 파일의 압축을 풉니다.
   - *(주의: `.github` 폴더는 숨김 폴더이므로 파일 탐색기에서 '숨긴 항목 표시'를 켜거나, 전체 파일을 드래그해서 업로드하세요.)*
2. 생성한 GitHub 저장소 화면에서 **uploading an existing file** 링크를 클릭합니다.
3. 압축을 푼 모든 파일과 폴더(`www`, `.github`, `package.json`, `capacitor.config.json`, `README.md`)를 드래그해 넣고 **Commit changes**를 누릅니다.

### 3단계: `.aab` 파일 다운로드하기
1. 저장소 상단 탭의 **Actions**를 클릭합니다.
2. 실행 중인 **Build Signed Android App Bundle (.aab)** 워크플로우가 초록색 체크 표시(약 2~3분 소요)가 될 때까지 기다립니다.
3. 완료된 항목을 클릭한 뒤 페이지 맨 아래 **Artifacts** 섹션에서 **`micro-invasion-release-aab`**를 클릭해 다운로드합니다.
4. 압축을 풀면 나오는 **`app-release.aab`** 파일을 Google Play Console에 그대로 업로드하시면 됩니다.

> **중요:** 함께 다운로드되는 `release.jks` 파일은 앱 서명 키입니다. 추후 앱 업데이트 시 동일한 키가 필요하므로 안전한 곳에 보관해 두세요! (비밀번호: `microinvasion123`, 별칭: `microinvasion`)
