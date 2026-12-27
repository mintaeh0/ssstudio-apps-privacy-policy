# URL 형식

```text
https://mintaeh0.github.io/ssstudio-apps-privacy-policy/?app=앱이름&lang=en&gplay=true&admob=true&fanal=true&fcrash=true&rcat=true
```

- 앱 이름은 제목과 본문에만 표시합니다. 모든 앱이 같은 한국어·영어 원문을 씁니다.
- `lang=ko`는 한국어, 나머지는 영어로 표시합니다.
- 실제 사용하는 서비스에만 `true`를 지정합니다. `gplay`는 Google Play 서비스, `admob`은 AdMob, `fanal`은 Google Analytics for Firebase, `fcrash`는 Firebase Crashlytics, `rcat`은 RevenueCat입니다. 링크와 처리 설명은 함께 표시됩니다.
- 별도 선택 동의를 받아 Android 설치·실행을 측정하는 앱은 `&meta=true`로 Meta App Events 안내를 추가합니다. 기본값은 숨김이며 인앱 광고 옵션과 독립적입니다.
- URL 맨 끝에 `#delete-account`를 붙이면 계정 삭제 안내와 이메일 요청 방법으로 이동합니다.
- 게시 전에 운영자, 연락처, 앱별 동의 방식, 보관 설정과 실제 개정일을 확인합니다. 공개 문안 변경은 같은 URL을 사용하는 모든 앱에 적용됩니다.
