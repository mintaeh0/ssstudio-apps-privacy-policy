# URL 형식

```text
https://mintaeh0.github.io/ssstudio-apps-privacy-policy/?app=앱이름&lang=en&gplay=true&admob=true&fanal=true&fcrash=true&rcat=true
```

- 앱 이름은 제목과 본문에만 표시합니다. 모든 앱이 같은 한국어·영어 원문을 씁니다.
- `lang=ko`는 한국어, 나머지는 영어로 표시합니다.
- 실제 사용하는 서비스에만 `true`를 지정합니다. `gplay`는 Google Play 서비스, `admob`은 AdMob, `fanal`은 Google Analytics for Firebase, `fcrash`는 Firebase Crashlytics, `rcat`은 RevenueCat입니다. 링크와 처리 설명은 함께 표시됩니다.
- 광고 효과 측정에 별도 동의를 받는 Android 앱은 `&meta=true`를 지정합니다. 사용하지 않으면 `&meta=false`로 명시합니다. 이전 링크를 위해 gplay=true이고 meta가 생략된 경우 해당 기능을 제공하는 버전에 한정한 일반 안내를 표시합니다.
- RevenueCat을 통한 Meta 구매 성과 측정에는 `&rcat=true&meta=true&roas=true`가 모두 필요합니다. 이전 Android 결제 화면이 gplay=true 및 rcat=true로 열리고 meta와 roas가 모두 생략된 경우에는 구매 측정 기능이 있는 앱에 한정된 안내도 표시합니다. 사용하지 않는 앱은 meta=false 또는 roas=false를 명시합니다. URL 옵션은 안내만 표시하며 데이터 수집을 활성화하거나 동의를 대신하지 않습니다.
- URL 맨 끝에 `#delete-account`를 붙이면 계정 삭제 안내와 이메일 요청 방법으로 이동합니다.
- 게시 전에 운영자, 연락처, 앱별 동의 방식, 보관 설정과 실제 개정일을 확인합니다. 공개 문안 변경은 같은 URL을 사용하는 모든 앱에 적용됩니다.
