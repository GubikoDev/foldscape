# Apple Silicon Mac 배포

macOS 번들 설정은 앱 아이콘, 프로젝트 MIT 라이선스, 제3자 고지를 `.app`에 포함하고 같은 앱을 담은 DMG를 만든다. 번들의 최소 OS 설정은 macOS 14.0이다. 지원을 안내할 때는 설치를 실제로 확인한 macOS 버전을 함께 적는다.

## 로컬 설치판 점검

Apple Silicon Mac에서 릴리스할 커밋을 체크아웃하고 저장소의 Node·npm 버전을 사용한다.

```bash
npm ci
npm run licenses:mac
git diff --exit-code -- licenses/MACOS-NOTICES.txt
CI=true APPLE_SIGNING_IDENTITY=- npm run bundle:mac
```

고지 생성기는 npm 운영 의존성·Tailwind CSS와 Apple Silicon용 Cargo 의존성을 확인한다. 패키지에 고지 파일이 없으면 지정된 upstream 커밋에서 원문을 가져온다. 잠금 파일을 바꾸면 고지의 변경분도 확인해 같은 릴리스에 커밋한다.

`.app`과 `.dmg`는 각각 `src-tauri/target/release/bundle/macos/`와 `src-tauri/target/release/bundle/dmg/`에 생긴다. 위 명령은 로컬 확인용 ad hoc 서명을 사용한다. Finder에서 앱의 **패키지 내용 보기 → Contents → Resources → licenses**를 열면 고지 원문을 볼 수 있다.

## GitHub에 설치판을 올릴 때

현재 배포판은 ad hoc 서명만 하고 Apple 공증은 받지 않습니다. 이유와 사용자 안내는 README의 "처음 실행할 때 경고가 나오는 이유"에 있습니다.

1. 배포할 커밋에서 `package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`의 버전이 같은지 확인합니다.
2. 위 로컬 설치판 점검 명령으로 `.app`과 `.dmg`를 만듭니다.
3. 무결성을 확인하고 체크섬을 기록합니다.

```bash
APP="src-tauri/target/release/bundle/macos/Directory UI Viewer.app"
VERSION=$(plutil -extract CFBundleShortVersionString raw "$APP/Contents/Info.plist")
DMG="src-tauri/target/release/bundle/dmg/Directory UI Viewer_${VERSION}_aarch64.dmg"

codesign --verify --deep --strict --verbose=2 "$APP"
hdiutil verify "$DMG"
shasum -a 256 "$DMG"
```

4. 가능하면 다른 Apple Silicon Mac에서 DMG를 내려받아 README 안내대로 처음 실행해 보고, 폴더 선택·취소, 보기 전환, 파일 보기, 다시 읽기를 확인합니다.
5. `v${VERSION}` 태그로 GitHub Release를 만들고 DMG, SHA-256, 확인한 macOS 버전을 올립니다.

나중에 Developer ID로 서명·공증하려면 `APPLE_SIGNING_IDENTITY`와 공증 인증 정보를 준비한 뒤 같은 명령으로 빌드합니다. 자세한 설정은 [Tauri macOS 서명 문서](https://v2.tauri.app/distribute/sign/macos/)를 따릅니다.
