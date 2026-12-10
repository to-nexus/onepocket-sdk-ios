# Changelog

## [Unreleased]

## [3.0.0] - 2026-12-10

원아이디(ONE ID) 로그인과 3.0 지갑 서버(one-wallet-api) 연동. 원아이디 키가 없는 앱은 2.x 동작이 그대로다.
기존 2.0 · 1.0 지갑은 원아이디 로그인 뒤 3.0 으로 가져온다(아래 「기존 지갑 가져오기」 항목).

### Fixed
- **찾지 못함 안내를 PIN 설정 안내와 한 화면으로** (DEV2TF-3560) — 기존 지갑을 찾지 못했을 때(`claim` 404 `NO_ACCOUNT`) 「No previous wallet found」 시트 뒤에 「PIN Setup Notice」 시트가 또 떠 새 지갑 만들기를 두 번 묻는 것처럼 보였다. 이제 찾지 못함 시트를 따로 띄우지 않고 PIN 설정 안내 화면의 제목을 「No previous wallet found」로, 맨 위에 찾지 못함 · 경고 문장을, 체크 뒤 주 버튼을 「Create new wallet」로 바꿔 한 번만 묻는다. 이 화면을 닫으면 전과 같이 `userRejected`. PIN 동의 화면은 다른 화면이 떠 있어 표시되지 못하면 1초 뒤 `unknown` 으로 끝난다(전에는 멈출 수 있었다 — 찾지 못함 시트와 같은 보호, 모든 새 지갑 경로에 적용). 안 쓰게 된 문구 키 `legacy_import.cancel` 삭제. 다른 새 지갑 경로의 PIN 안내 화면은 그대로. 공개 API 변경 없음. 요구사항 `legacy-import.md` AC-11 · AC-21
- **기존 원포켓 회원 전환 확인 시트** (GASPQA-6855) — 2.0 가져오기 확인 시트를 정본 원포켓 시안(Figma node 40000076:29610)으로:
  제목 「Link Your Wallet to ONEid」(20pt), 안내 「Your wallet and assets are safe. …」, 주 버튼 「Continue」. 주소 박스 · 체크 아이콘은 뺐다
  (가져올 주소는 봉투 `expected_address` 에만 쓴다). 1.0 안내 · 찾지 못함 · 경고 · 완료 시트는 그대로. 공개 API 변경 없음
- **기존 지갑 가져오기 `429` 에 다시 시도할 시각** (DEV2TF-3292) — 지갑 API `429` 본문에 `retry_after`(초)가 있으면 `LegacyMigrationStopReason.pinLocked(until: 지금 + retry_after)` 로 멈춘다(전에는 시각 없는 `.retryLater` → 앱이 "Too many attempts" 만 안내). 값이 없으면 그대로 `.retryLater`. 공개 API 변경 없음, one-wallet-api v0.7.38 부터. 요구사항 `legacy-import.md` AC-15
- **원아이디 모드 탈퇴가 회원 데이터를 지움** (GASPQA-6852) — Private SDK `withdraw()` 가 원아이디 세션이면 SDK 가 구 1.0 · 2.0 원본(`POST /v1/wallets/legacy-deletions`, 응답 대기 330초) → 활성 3.0 지갑 전부(`DELETE /v1/wallets/{addr}`) → 원아이디 로그아웃 + 2.x 저장소 · 토큰 정리 순으로 지운다(서버 설계 DES-0033). **모두 지울 수 있을 때만 지우고, 중간에 멈추면 아무것도 지우지 않는다**(결정 0014, 12/7 PO 결정 대체). 2.0 원본(`v2`)이 있으면 PIN 화면 전에 SDK 안내 시트(체크박스 「To complete account deletion, you must enter your ONEpocket PIN from before the ONEid integration.」, 체크 전 「Continue」 비활성, 닫으면 `userRejected`)를 띄우고, 「Enter ONEid PIN」 → 「Enter pre-ONEid PIN」 을 차례로 묻는다(2.0 PIN 화면의 "닫으면 계속 진행" 안내는 없앰). `v1` · 원본 없음은 시트 없이 기존 「Enter ONEpocket wallet PIN」 하나. 3.0 지갑마다 PIN 이 다를 수 있어, 첫 PIN 이 맞지 않는 지갑은 **원본 삭제 전에** 지갑마다 「Enter wallet PIN」 화면(Wallet {n})으로 받아 `/pin/verify` 로 확인한다(같은 지갑에 같은 PIN 은 한 번만, 3.0 삭제 단계에서는 PIN 화면 없음). PIN 화면을 닫으면 `userReject`, 지갑이 잠기면 잠금 오류 — 아무것도 지우지 않는다. 원본 판정 · 삭제가 실패하면 새 오류 `withdrawalStopped(reason:)`(`WITHDRAWAL_STOPPED`, 「Your account could not be deleted. Please try again later.」, 이유 코드 `LEGACY_PIN_LOCKED` · `SUPPORT` · `RETRY_LATER` · `UNAVAILABLE` · `LEGACY_RESULT_UNKNOWN` · `LEGACY_DELETION_INCOMPLETE` — Android 와 같음)로 멈추고 3.0 지갑을 지우지 않는다. 3.0 지갑이 남으면 로그아웃 없이 `withdrawalIncomplete(remainingWallets:)`(`WITHDRAWAL_INCOMPLETE`). **공개 API 변경**: `ONEpocketOneWalletPrivateOperations.withdrawAccount(pin)` 제거 → `withdraw()`(화면은 SDK 가 띄움), `ONEpocketPrivateSDK.withdraw()` 가 `@discardableResult WithdrawalResult`(`legacy: LegacyWithdrawalOutcome` — `DELETED` · `NO_ACCOUNT` · `NOT_APPLICABLE` · `walletsDeleted` · `extraPinPrompts`) 반환, `ONEpocketError.withdrawalStopped(reason: LegacyWithdrawalSkipReason)` 추가(앱의 `switch` 가 `ONEpocketError` 를 빠짐없이 나열하면 케이스 추가 필요). `LegacyWithdrawalOutcome.skipped` · `LEGACY_PIN_CANCELLED` 는 남겼지만 더 나오지 않는다(deprecated). 활성 지갑이 없으면 이전과 같이 PIN 확인 뒤 로그아웃만, 지갑이 하나도 없으면 PIN 없이 로그아웃만. 2.x 탈퇴는 그대로(`legacy == .notApplicable`). 결정 0013(0012 대체) · 0014, 요구사항 `oneid-onewallet.md` AC-17 ~ 17h

### Added
- **원아이디 세션에 이메일 · 로그인 수단** (DEV2TF-3262) — `ONEpocketOneIdSession` 에 `email: String` · `idType: String`(모르면 빈 문자열).
  이메일은 one-oauth 교환 응답 id_token 의 `email`(교환 scope 를 `openid profile email offline_access` 로), 없으면 ONE ID id_token 의 `email`.
  `idType` 은 ONE ID id_token 의 `id_type` 원문(`GOOGLE` · `APPLE`). 로그인할 때만 받아 세션에 저장하고 갱신해도 유지한다 —
  이 버전 전에 로그인한 세션은 다시 로그인할 때까지 빈 문자열이다. 이메일 · `id_type` 은 앞뒤 공백을 지운다(Android 와 같음).
  이메일은 SDK 로그 · `description` · `debugDescription` · `dump` 에 남기지 않는다(`hasEmail` 만). 운영 one-oauth 클라이언트가 `email` scope 를 허용해야 한다.

### Changed
- **1.0 백업 회원 `v1` 가져오기의 기대 주소** (DEV2TF-3246) — 1.0 데이터가 있는 기기(백업 · 로컬)에서 앱이 `deviceWalletAddress` 를 넘기면
  `v1` 가져오기 요청에 그 주소를 `expected_address` 로 싣는다(1.0 데이터는 서버 백업을 기기로 받아 쓰므로 같은 지갑).
  서버는 `v1` 완료 때 대조한다(cross-wallet-native 결정 0008, 2026-11-27 서버 코드 확인) — 새 PIN · 복구 PIN 입력 뒤 거절되며 복구 PIN 시도 1회가 쌓인다.
  1.0 가져오기가 받은 `409 SOURCE_MISMATCH` 뒤 다시 읽어도 `v1` 이면 다시 가져오지 않고 `legacyMigrationStopped(.accountMismatch)`
  (2.0 가져오기의 409 뒤 `v1` 은 1.0 가져오기로 — Android 와 같음). 서버 비교는 대소문자를 무시한다(`EqualFold`). 서버가 복구 PIN 확인 뒤 주소를 대조하므로, 다른 계정이 기기 계정의 복구 PIN 을 넣으면 불일치가 아니라 복구 PIN 오류로 끝난다.
  주소를 넘기지 않으면 지금과 같다. 요구사항: `context/features/legacy-import.md` AC-10 · AC-22

### Added
- **기존 지갑 가져오기 — 기기 지갑과 다른 원아이디 계정 판정** (DEV2TF-3246) — `createWallet(migrateAutomatically:legacyV1:deviceWalletAddress:)`.
  호스트 앱이 기기에 남은 기존 지갑(2.x · 1.0)의 주 주소를 넘기면, 로그인한 원아이디 계정의 지갑이 그 주소가 아닐 때 PIN · 서버 변경 전에
  `legacyMigrationStopped(.accountMismatch)` 로 멈춘다 — 3.0 지갑이 이미 있는 계정(PIN 화면 전, 앱 값으로만 대조), `v2` index 0 이 알려진
  기기 주소(2.x 저장소 값 · 앱 값) 중 하나라도 다를 때, `choice=new` 인데 기기에 지갑이 있을 때, 1.0 데이터 없이 앱 주소만 있는데 이 계정에
  2.0 지갑이 없을 때(404 · `v1` · 출처 없음 — 새로 만들지 않음). 기본값 `nil` 이어도 2.x 세션이 남은 기기의
  `choice=new` 는 이제 새로 만들지 않고 멈춘다(전에는 새로 만듦). 요구사항: `context/features/legacy-import.md` AC-22

### Changed
- **기존 지갑 가져오기 2.0 확인 시트 리뉴얼** — 제목 「You already have a ONEpocket」, 체크 아이콘이 있는 주소 박스, 연결 안내 문구
  (원포켓 리뉴얼 시안). 확인 시트의 PIN 잠금 안내 줄은 시안대로 뺐다. 모든 가져오기 시트 제목 18pt
- **기존 지갑 가져오기 안내 화면** — 원아이디 모드 `createWallet()` 의 가져오기 안내 · 확인(2.0 · 1.0 안내, 찾지 못함, 새로 만들기 경고,
  완료)을 시스템 알림 대신 하단 시트로 띄운다(원포켓 시안). 색은 `SDKConfig.themeTokens` 를 따른다. 2.0 안내 문구를 바꾸고
  가져올 주소는 카드로, 틀린 PIN 이 기존 지갑 잠금에 쌓인다는 안내는 따로 보인다. 바깥(dim) 탭은 취소와 같다(`userRejected`).
  요구사항: `context/features/legacy-import.md` O-2

### Changed
- **원아이디 로그인 계정 선택** (DEV2TF-3223) — `signInWithOneId()` 가 ONE ID 인가 요청에 늘 `prompt=select_account` 를 싣는다. ONE ID 로그인 세션이
  남아 있어도 로그인 화면(IdP 선택) · Google 계정 선택이 나와 로그아웃 뒤 다른 계정으로 들어올 수 있다(Apple 은 계정 선택 옵션 없음).
  ONE ID 세션은 지우지 않는다. 공개 API 변경 없음. 근거: 연동규격서 1.1 인가 요청 `prompt`(2026-11-30), Android 와 같게.
  요구사항: `context/features/oneid-onewallet.md` AC-3b

### Fixed
- **PIN 화면 틀린 PIN 안내** (DEV2TF-3167) — one-wallet(원아이디 모드)은 틀린 PIN 에 남은 시도만 줘(`PinLockInfo.maxAttempts` 0)
  SDK PIN 화면(원아이디 모드 로그인 PIN 확인 · 서명 · 전송 · 가져오기 2.0 PIN)이 "Attempt -4 of 0" 을 띄우던 것을, 전체 횟수를 모르면
  「Incorrect PIN. n attempt(s) remaining.」만 보이게 했다. 1.0 복구 PIN 화면에도 같은 규칙을 넣었다(방어 — 지금 그 화면으로 오는 잠금은
  2.x 경로뿐이라 전체 횟수가 있다). 2.x 처럼 전체 횟수를 주면 지금처럼 잠금 경고와 몇 번째인지 보인다. 잠금(남은 시도 0) · 영구 잠금 처리는 바뀌지 않았다

### Changed
- **원아이디 모드 `createWallet()` 기존 지갑 분기** (DEV2TF-3167) — 지갑이 이미 있으면 PIN 을 받아 `/pin/verify` 로 확인하고 저장 PIN 으로 둔 뒤
  주소를 돌려준다(전에는 PIN 없이 주소). Android 와 같게 맞췄다 — 재설치 등으로 저장 PIN 이 없는 기기에서 로그인 때 PIN 이 복구된다.
  PIN 화면을 닫으면 `userReject`. 요구사항: `context/features/oneid-onewallet.md` AC-9

### Added
- **원아이디 모드 기존 지갑 가져오기** (DEV2TF-3167) — 원아이디 세션에서 `createWallet()` 은 지갑이 없으면 기존 지갑 가져오기 판단을
  **반드시 먼저** 한다(결정 0011). 기존 2.0 회원은 가져올 주소를 보여 주고 2.0 PIN 으로, 1.0 백업 회원은 새 PIN · 1.0 복구 PIN 으로 같은 주소의
  3.0 지갑을 가져온다. 가져올 지갑이 없거나(`imports/source` `none`) 구 계정이 없을 때(`claim` 404 `NO_ACCOUNT`, 사용자 선택 · 경고 뒤)만 새로 만든다.
  막히면 새 지갑 없이 `ONEpocketError.legacyMigrationStopped(LegacyMigrationStopReason)`(`errorCode` `LEGACY_MIGRATION_STOPPED`, numeric `code` 없음,
  로그아웃 신호 아님)로 끝난다 — 이유: `support` · `accountMismatch` · `convertLegacyFirst` · `importUnavailable` · `pinLocked(until:)` · `retryLater`.
  `createWallet(migrateAutomatically:legacyV1:)` 에 기기의 1.0 데이터(`LegacyV1DeviceState` `.none` · `.local` · `.backup`, 기본 `.none`)를 넘긴다.
  기기의 2.x 지갑은 SDK 가 2.x 저장소로 확인한다. `signInWithOneId()` 는 ONE ID 콜백의 `encrypted_idp_sub` 를 one-oauth 토큰 교환에
  `encrypted_idp_sub` · `idp_state` 로 싣는다(값 없으면 생략, 로그 없음). 새 case 라 `default` 없는 `switch` 는 이 case 를 추가해야 컴파일된다.
  가져오기 화면 문구는 기획 확정 전 임시(en · ko). 서버 규격은 dev · stage 초안(운영 미배포) — `claim` 404 `reason` 은 dev · stage 에만 있어 운영 배포 전엔 404 가
  모두 `support` 다. **운영 서버에 가져오기 · onboarding 이 배포되기 전에는 운영 앱에 내지 않는다**(onboarding 이 없으면 원아이디 모드 지갑 생성이 막힌다).
  `migrateAutomatically: false` 면 가져오기 · 찾지 못함 화면이 필요할 때 `migrationRequired`. 본문을 남기지 않는 원아이디 · one-wallet 네트워크는 debug 로그에서 URL 쿼리도 가린다.
  요구사항: `context/features/legacy-import.md`
- **접속 국가 차단 오류** (DEV2TF-3141) — one-wallet-api 가 HTTP 403 · code `COUNTRY_BLOCKED` 를 주면 공개 오류
  `ONEpocketError.countryBlocked`(`errorCode` `COUNTRY_BLOCKED`, numeric `code` 없음)로 낸다. 로그아웃 신호가 아니고(`requiresSignOut == false`)
  재시도하지 않는다. 문구는 SDK 다국어 리소스(en · ko). 새 case 라 `default` 없는 `switch` 는 이 case 를 추가해야 컴파일된다.
  국가 차단으로 끝난 PIN 변경은 저장 PIN 을 지우지 않는다. 원아이디 세션이 저장된 상태의 2.x `signIn` · `signInAgain` · `signInWithJWT` 는
  로그인 직후 지갑 확인이 막히면 이 오류를 던지며, 이때 2.x 세션(토큰)은 이미 저장돼 남는다.
  서명 · 전송은 서버에 묻기 전에 PIN 입력 · 생체 인증이 먼저 나와 그 뒤에 이 오류를 받는다.
  요구사항: `context/features/oneid-onewallet.md` AC-10a
- **원아이디 로그인 화면 언어 지정** (DEV2TF-3120) — `signInWithOneId(language: SDKLocale? = nil)`.
  넘긴 값(`.ko` · `.en`)을 ONE ID 인가 요청 `lang` 으로 보낸다. 인자 없이 부르면 전과 같이 `lang` 을 보내지 않아 ONE ID 웹이
  기기 언어를 따른다(한국어 기기면 한국어 화면). `SDKConfig.locale` 은 ONE ID 화면에 쓰지 않는다 — 앱 언어와 맞추려면 여기에 넘긴다.
  소스는 그대로 컴파일되지만 3.0.0-beta.1 ~ 3 바이너리로 빌드한 앱은 다시 빌드해야 한다. 요구사항: `context/features/oneid-onewallet.md` AC-3a
- **생체 인증 사용 의향 조회 · 삭제 공개 API** (DEV2TF-2952) — `ONEpocketSDK` 의 `biometricPreference() -> Bool?` ·
  `clearBiometricPreference()`(인스턴스), 그리고 SDK 인스턴스가 없을 때(생성 전 · `signOut()` 뒤) 쓰는 같은 이름의 static 버전. `isBiometricEnabled()` 는 저장 PIN 이 지금 생체로 보호되는지만 알려 줘,
  저장 PIN 을 지우거나 보호 정책으로 폐기하면 사용자가 설정을 끄지 않았어도 `false` 가 된다. 의향은 그때도 남아
  다음 PIN 저장에 적용되므로, 생체 설정 표시에는 이 값을 함께 본다(기록 없음은 `nil`). 의향 삭제는 저장 PIN 을 지우지 않으며
  계정 삭제 · 앱 초기화 때 호스트 앱이 부른다. `PasswordStorePort` 에 같은 요구사항을 기본 구현(`nil` · 아무 일 없음)과 함께
  추가해 기존 구현체는 그대로 컴파일된다. 요구사항: `context/features/biometric-settings.md`

### Fixed
- **원아이디 모드 확인 화면 없는 서명 · 전송** (DEV2TF-2909) — `ONEpocketPrivateSDK` 의 `signMessageSkipConfirm` ·
  `signTypedDataSkipConfirm` · `signTransactionSkipConfirm` · `sendTransactionSkipConfirm`(· `...WithWaitForReceiptSkipConfirm`)이
  원아이디 세션에서 2.x 토큰을 먼저 확인해, 2.x 토큰이 없는 원아이디 사용자는 서명 요청 전에 늘 `sessionExpired` 였다.
  원아이디 모드면 공개 API 서명과 같은 PIN 흐름으로 보낸다.
  `ONEpocketOneWalletPrivateOperations.withSigningPin` · `ONEpocketOneWalletSigningRequest` 추가

### Changed
- **2.x `setBiometricEnabled` 가 입력 PIN 을 서버로 확인한 뒤 저장** (DEV2TF-2953) — 저장 PIN 이 없을 때 PIN 화면에서 받은 PIN 을
  `POST /mnemonic/verify-password` 로 확인한 뒤에만 저장한다(원아이디 모드는 DEV2TF-2910 부터 같았다). 전에는 확인 없이 저장해
  틀린 PIN 으로도 생체 설정 변경이 성공하고, 다음 서명에서 틀린 PIN 으로 시도 횟수를 썼다. 틀리면 PIN 화면에서 다시 받고,
  잠기면 화면 안에 잠금 안내, 닫으면 `userReject`. 확인할 수 없으면(세션 없음 → `sessionExpired`, 네트워크 오류) 저장하지 않고
  그 오류를 던진다 — 2.x 세션이 없으면 PIN 화면을 띄우기 전에. 확인 호출은 PIN 화면을 띄울 때 정한 경로로 고정하고,
  그 사이 원아이디 로그인 · 로그아웃으로 저장 PIN 세대가 바뀌면 2.x PIN 을 저장하지 않는다(세대 확인 · 쓰기는
  `OneWalletPinStore` 쓰기 차례에서 한 번에, 이때는 오류 없이 끝나니 결과가 중요하면 `isBiometricEnabled()` 로 다시 확인). 요구사항: `context/features/biometric-settings.md` AC-6 ~ AC-9
- **원아이디 모드 PIN 을 2.x 와 같게 저장** (DEV2TF-2910) — 메모리 15분 재사용 · 위험 요청(승인 · Permit) 재확인을 없애고,
  2.x 와 같은 Keychain 항목에 저장해 만료 없이 재사용한다. 앱을 다시 실행해도 PIN 을 다시 묻지 않는다.
  생체 보호는 2.x 와 같이 `setBiometricEnabled` 가 정한다. 원아이디 로그인 · 로그아웃 · 탈퇴 · 세션 종료 감지 때 저장 PIN 을 지운다
  (원아이디 로그인 때 남아 있던 2.x PIN 도 지운다). 결정: `context/decisions/0010-oneid-pin-same-store-as-2x.md`
  원아이디 모드에서 저장 PIN 이 없을 때 `setBiometricEnabled` 는 입력 PIN 을 서버로 확인한 뒤 저장한다.
  `ONEpocketPrivateSDK.savePin` 은 확인하지 않으므로 앱이 확인한 PIN 만 넘긴다.

### Added
- **원아이디 로그인(3.0) 공개 API** (DEV2TF-2817 · 2818 · 2819 · 2820 · 2857 · 2858) — `isOneIdLoginAvailable()` ·
  `signInWithOneId()` · `getOneIdSession()` · `signOutOneId()`, `ONEpocketOneIdSession`(userId · expiresAt · scope, 토큰은 담지 않음).
  ONE ID PUBLIC 클라이언트로 PKCE(S256) 로그인(`ASWebAuthenticationSession`, CrossWebAuthKit) → one-oauth 토큰 교환
  (SPEC-0015 Rule 5, `bundle_id` 앵커) → one-oauth 세션. id_token 은 `aud` · `exp` · `sub` 를 확인한다(서명 · `iss` 는 확인 안 함).
  세션은 2.x 와 별도 Keychain service `io.crosstoken.crossxsdk.oneid` 에 두고, 만료 60초 전 갱신 · refresh 회전,
  종료 사유(`session_evicted` · `session_revoked` · `session_expired` · 그 밖 4xx — 408 · 429 제외)면 세션을 지우고,
  응답 없음 · 408 · 429 · 5xx 같은 일시 오류면 세션을 유지한 채 오류를 돌려준다(`getOneIdSession()` 포함). 원아이디 요청은 전용
  네트워크로 보낸다(본문 로그 없음 · SDK 기본 헤더 없음). 사용자가 로그인 화면을 닫으면 `userRejected`, 호출한 Task 가
  취소되거나 갱신 중 세션이 바뀌면(로그아웃 · 재로그인) `CancellationError`. 교환 뒤 정리 `/logout` 과 `signOutOneId()` 의
  서버 호출은 호출자의 취소와 떼어 보내, 취소돼도 서버 세션이 남지 않는다
- **원아이디 설정 Info.plist 키** — `CROSSxOneIdAuthorizeBaseURL` · `CROSSxOneIdTokenBaseURL` · `CROSSxOneIdClientId` ·
  `CROSSxOneIdRedirectURI` · `CROSSxOneOAuthIssuer` · `CROSSxOneOAuthClientId` **여섯 개를 모두 넣거나 모두 뺀다**(기본값 없음).
  지갑 서버 주소 `CROSSxOneWalletAPIBaseURL`(one-wallet-api `/embed/v1`, DEV2TF-2872)은 별도 키다. 키가 없거나 잘못돼도
  SDK 초기화는 그대로 되고, 원아이디 로그인 · 지갑 호출 때 `configurationMissing` 으로 끝난다. **원아이디 키가 없는 앱은
  2.x 동작이 그대로다**
- **원아이디 모드 지갑** (DEV2TF-2872 · 2873 · 2874 · 2875 · 2876) — 원아이디 세션이 있으면 기존 공개 지갑 API
  (`checkWallet` · `createWallet` · 주소 · 메시지 · typed data · 트랜잭션 서명 · 전송)가 3.0 지갑 서버(one-wallet-api)로 동작한다.
  신규 사용자는 `createWallet()` 에서 PIN 설정 뒤 지갑을 만들고, 지갑이 있으면 PIN 없이 주소를 돌려준다. PIN 은 HPKE 인증
  봉투와 서버 발급 키(B 키)로 보낸다. 경로는 공개 호출마다 진입 시점에 고정하며, 원아이디 세션이 끝나면(`requiresSignOut`)
  `signOut()` · `signOutOneId()` · 재로그인 전까지 지갑 호출이 같은 오류로 끝난다(2.x 로 넘어가지 않음). 종료 사유를 원아이디
  Keychain 에 남겨 앱을 다시 실행해도 유지한다(DEV2TF-2907, 토큰 아님). 2.x 로그인 성공도 재로그인으로 보아 이 상태를 푼다.
  `requiresSignOut` 을 받으면 `signOut()` 또는 `signOutOneId()` 를 먼저 부르는 것을 권장한다. 메모리 PIN 은 15분 재사용하되
  권한 위임 요청(approve · setApprovalForAll · increaseAllowance · Permit2 approve, Permit 계열 typedData)과
  해석할 수 없는 typedData 는 매번 다시 묻는다. 지갑 서버 401 은 `tokenExpired`(로그아웃 신호 아님).
  `from` 이 없는 트랜잭션은 지갑 주소(index 0)로 nonce 를 채운다. 원아이디 모드에서 `getUserInfo()` 는 `notImplemented`
  (사용자 id 는 `getOneIdSession().userId`)
- `ONEpocketError`에 원아이디 오류 11종 (공개 API 추가, DEV2TF-2821) — `oneIdTermsNotAgreed` ·
  `oneIdAccountNotFound` · `oneIdServiceNotLinked` · `oneIdAuthorizationFailed(error:)` · `oneIdStateMismatch` ·
  `oneIdIssuerMismatch`(현재 `iss` 를 확인하지 않아 발생하지 않음) · `oneIdTimeout` · `oneIdSessionEvicted` · `oneIdSessionRevoked` · `oneIdSessionExpired` ·
  `oneIdSessionInvalid`. `errorCode`는 JS SDK와 같은 `ONEID_*`, 세션 종료 4종은 `requiresSignOut == true`.
  **`ONEpocketError`를 빠짐없이 `switch`하는 호스트는 `default` 처리가 필요하다**
- `URLSessionAdapter.init(session:defaultTimeout:defaultHeaders:logsBodies:)` — Debug 로그에 요청 · 응답 본문을 남길지.
  기존 init 은 그대로 둔다(바이너리 호환)
- 원아이디 모드 PIN 확인 · 변경 · 반출 · 주소 이름 · 지갑 삭제 (DEV2TF-2892) — one-wallet-api `pin/verify` · `PUT pin` ·
  `exports`(니모닉 · 개인키) · `PATCH addresses` · `DELETE /wallets/{addr}`(command `delete` 16). 공개 `verifyPassword` ·
  `changePassword` · `exportMnemonic` · `exportPrivateKey` · `setAddressNames` 가 원아이디 세션이면 이 경로로 동작하고,
  `ONEpocketPrivateSDK` 의 니모닉 · 개인키 열람 · PIN 변경 · 탈퇴도 원아이디 모드를 지원한다(매번 Enter PIN 모달, Keychain 미사용,
  탈퇴는 지갑 영구 삭제 뒤 원아이디 로그아웃). `ONEpocketSDKContext.oneWallet`(`ONEpocketOneWalletPrivateOperations`) 추가.
  share C · 복구 · 2.x 지갑 전환은 원아이디 모드에서 계속 `NOT_IMPLEMENTED`

### Changed
- `signOut()` 이 원아이디 세션도 끝낸다 — 순서: 원아이디 지갑 상태 · B 키 폐기 → 원아이디 로그아웃 → 메모리 PIN →
  기존 2.x 정리. 원아이디 세션과 2.x 토큰이 함께 있으면 지갑 호출은 원아이디가 우선이며 2.x 토큰은 지우지 않는다

## [2.5.1] - 2026-11-06

이행점검(2026-10-15) 잔존 Medium 3건 조치, SkipConfirm PIN 폴백, 니모닉·개인키 조회 PIN 강제 옵션.

### Security
- 로그아웃 뒤 완료된 토큰 갱신이 세션을 다시 설치하던 문제 (M-NEW-006) — 갱신은 시작 시점의
  세션 세대에 묶이고, 응답 도착 시 세션이 바뀌었으면 메모리·Keychain에 설치하지 않고
  `CancellationError`로 끝난다(세션 만료 `sessionExpired`와 구분). 같은 Keychain service·
  accessGroup을 쓰는 SDK 인스턴스끼리 로그아웃 세대를 공유한다
- 생체 등록 변경 후 기존 PIN 캐시가 열리던 문제 (M-NEW-007) — 생체 보호 PIN을
  `biometryCurrentSet`으로 저장. 이전 버전의 `biometryAny` 캐시는 사용하지 않고 삭제하므로
  **업데이트 후 생체 사용자는 PIN을 한 번 다시 입력**해야 한다. 다시 입력한 PIN은 생체 보호로 저장한다
- 생체 잠금 등 일시 불가 시 PIN 캐시가 생체 보호 없이 재저장되던 문제 (M-NEW-008) —
  잠금과 미등록을 구분하고, 생체 보호를 원하는데 지금 쓸 수 없으면 보호 없이 저장하지 않는다
  (`PasswordStoreError.biometryUnavailable`, 기존 캐시는 유지). 생체 보호를 원하는 등록 기기에
  남은 보호 없는 캐시도 사용하지 않는다. 미등록 기기의 일반 저장, `useBiometric: false` 저장은 그대로

### Added
- `StoragePort.sessionScopeID` (기본 구현 `nil`) — 같은 저장 영역을 쓰는 인스턴스 식별
- `PasswordStoreError.biometryUnavailable`
- Private SDK `getMnemonic(requirePin:)`, `getPrivateKey(index:requirePin:)` — `requirePin: true`면
  Keychain(생체 인증) PIN을 쓰지 않고 항상 Enter PIN 모달을 표시하며, 입력한 PIN은 Keychain에 저장하지 않는다.
  기본값 `false`라 기존 호출 동작은 같다

### Changed
- `setBiometricEnabled(true)`가 생체 잠금 중이면 `ONEpocketError.biometricFailed`를 던진다
- Private SDK `*SkipConfirm`: PIN 캐시가 없거나(미저장·보호 정책으로 폐기·생체 실패/취소) 캐시된 PIN이
  서버에서 불일치로 거부되면 `userReject`/`passwordWrong`으로 끝내지 않고 Enter PIN 모달로 같은 작업을
  계속한다. 불일치한 캐시는 삭제하고 성공한 PIN을 다시 캐시한다. 확인 UI는 여전히 표시하지 않으며,
  prepare는 PIN 시도마다 새로 한다

### Fixed
- 캐시된 PIN이 `passwordLocked`로 거부되면 캐시를 지우지 않아, 잠금이 풀린 뒤에도 같은 틀린 PIN으로
  시도 횟수를 계속 소모하던 문제 — 항상 캐시를 지운다. 잔여 시도가 남았으면(미잠금) `passwordWrong`과
  같이 Enter PIN 모달로 넘어가고, 잠겼으면 `passwordLocked`를 그대로 던진다 (공개·Private SDK 공통)
- SkipConfirm 트랜잭션에서 PIN 재입력마다 가스·nonce RPC를 다시 조회하지 않는다 (prepare만 시도마다)

## [2.5.0] - 2026-09-15

ONEpocket 리브랜딩을 위한 신규 Swift API를 추가하고 기존 CROSSx API를 deprecated 호환 alias로 유지합니다.

### Added
- `ONEpocketSDK`, `ONEpocketSDKContext`, `ONEpocketOAuthAdapter`
- `ONEpocketPrivateSDK`
- `ONEpocketError`

### Deprecated
- `CROSSxSDK`, `CROSSxSDKContext`, `CROSSxOAuthAdapter`
- `CROSSxPrivateSDK`
- `CROSSxError`

기존 API 시그니처와 에러 case는 변경되지 않으며 신규 코드에서는 ONEpocket 타입을 사용합니다.
모듈명(`import CROSSxCoreSDK`)·URL scheme(`crossx-*`)·Keychain 저장 키와 서비스 이름은
사용자 기기와 OAuth 화이트리스트에 이미 등록돼 있어 의도적으로 유지합니다.

### Fixed
- 4xx/5xx 응답 바디를 `NetworkError`에 보존 — 게이트웨이는 헤더 누락·화이트리스트 문제를
  HTTP 200 + 음수 code로 반환하므로 단말에서 보이는 실제 4xx는 CloudFront geo restriction·WAF
  처럼 엣지에서 잘린 경우다. 기존에는 상태 코드만 남기고 바디를 버려 원인을 알 수 없었다.
  `responseBody`로 원문 노출(HTML은 태그 제거 후 200자 제한), 기본값 `nil`이라
  기존 호출부·패턴 매칭 영향 없음
- `BrandCompatibilityTests`가 버전 리터럴을 직접 비교해 릴리즈 bump마다 실패하던 문제

### Changed
- `update-version.sh` / `tag-release.sh`가 개명된 `ONEpocketSDK.swift`를 탐색하도록 수정
  (구 경로 폴백 유지, 후보가 없으면 조용히 넘어가지 않고 실패)

## [2.4.0] - 2026-08-18

PIN 종단 암호화(E2E) 적용 및 ONEwallet → ONEpocket 브랜드 정리.

PIN을 더 이상 평문으로 전송하지 않습니다.

### Added
- `PinEncryptorPort` / `PinEncryptionAdapter` — `GET /api/v1/pin-key` 공개키 조회(5분 캐시) 및
  `"<keyVersion>.<base64url(ciphertext)>"` 봉투 생성
- `RSAOAEPEncryptor` — RSA-OAEP-SHA256(MGF1-SHA256, 빈 label) 암호화 및 SPKI → PKCS#1 공개키 변환
- `CROSSxError.invalidEncryptedPin`(-10045), `.pinPolicyViolation`(-10046), `.pinEncryptionFailed`

### Changed
- `password` / `newPassword` / `recoveryPin`을 포함하는 모든 Gateway 요청이 암호화된 PIN을 전송
  (HMAC은 암호문이 포함된 최종 body 기준으로 계산)
- `-10045` 수신 시 공개키 캐시 무효화 후 1회 자동 재시도 (키 로테이션 대응)
- PIN 모달이 `-10046`을 인라인 정책 안내로 표시 (모달 유지)
- 공개 SDK API 시그니처는 변경 없음 — 호출자는 평문 PIN을 그대로 전달
- 브랜드명·아이콘 에셋 ONEwallet → ONEpocket (SDK 로컬라이즈 문구·샘플 앱·프리뷰 픽스처)
- OAuth 도메인을 ONEwallet 기준으로 변경, 샘플 Dev 환경 전환 (CRS-11257)
- Import from Social Backup 문구 변경 (CRS-12120)
- 로그인 약관·개인정보처리방침 URL을 앱 기준으로 변경 (CRS-12207)
- 마이그레이션 화면 아이콘을 ONE Wallet 지갑 아이콘으로 통일
- onepocket-sdk-ios 배포 레포로 릴리즈 미러링 (CI)

### Fixed
- `L10n.currentLocale` 누락으로 `swift build`가 실패하던 문제
- 다크모드에서 애플 로고가 검정으로 표시되던 문제

## [2.3.2] - 2026-07-15

CROSSx → ONEwallet 리브랜딩.

### Changed
- SDK 네이밍·표기를 ONEwallet 기준으로 변경 (CRS-10597)
- Chain명 변경 (CRS-11257)
- Approve 버튼명 변경 (CRS-10448)

### Fixed
- 빌드 실패 수정

## [2.2.0] - 2026-05-18

### Added
- Tx History 인터페이스 (CRS-9071) — 신규 API Spec 적용 및 tx 적재 API 변경
- OAuth 요청에 언어 query 추가 (CRS-9462)
- locale sync 및 docs sync rule (CRS-9460, CRS-9439)

### Changed
- `CROSSxCoreSDK`를 dynamic framework로 빌드
- `tag-release.sh`에 소비자 빌드 검증 단계 추가, 검증 후 `build/` xcframework 보존
- CROSSxSampleXCFramework Tuist 프로젝트 추가

### Fixed
- 리소스 번들 위치를 잘못 찾던 문제
- `defaultLocalization` 누락으로 번역이 적용되지 않던 문제
- 샘플 앱 이름이 SDK config에 전달되지 않던 문제
- wallet v2 endpoint를 staging과 정렬

## [2.0.4] - 2026-05-12

### Added
- 로케일을 SDK 외부에서 설정 가능하도록 변경

### Fixed
- 바이너리 릴리즈에 `CROSSxCoreSDK` 리소스가 누락되던 문제
- 바이너리 패키지 `defaultLocalization` 미지정
- 지갑 선택기 동기화 문구

### Changed
- 릴리즈 자동화 스크립트 정비 및 SDK 로케일 설정 문서화

## [2.0.3] - 2026-04-27

### Fixed
- 토큰 만료 → 만료 팝업 → 재로그인 시 다른 계정으로 로그인되던 문제 (CRS-9039)

## [2.0.2] - 2026-04-23

### Fixed
- 과도한 방어 로직(ACL self-heal)으로 인한 사이드 이펙트 제거 (CRS-8788)

## [2.0.1] - 2026-04-22

### Removed
- `setBiometricReuseDuration`

### Fixed
- 세션 만료 시 생체 인증이 3회 발생하던 문제 (CRS-8788)
- `signInWithJWT` PIN 캐시 클리어 변경을 되돌림 (1.4.2에서 도입)

## [2.0.0] - 2026-04-21

### Added
- internal SDK에서 Confirm 창을 skip하는 인터페이스 (CRS-8788)

## [1.4.2] - 2026-04-20

### Changed
- `JWTSignInUseCase`를 Firebase IdToken 기반 로그인으로 전환

### Fixed
- `signInWithJWT` 시 이전 세션 PIN 캐시 클리어

## [1.4.1] - 2026-04-16

### Added
- 지갑 portrait

## [1.4.0] - 2026-04-10

### Added
- `setAddressNames` 인터페이스

### Changed
- refresh API path를 `refresh` → `refresh/simple`로 변경

## [1.3.13] - 2026-04-17

1.4.x 와는 별개 계보의 유지보수 릴리즈입니다. (1.3.14는 버전 상수 bump만 포함)

### Changed
- `JWTSignInUseCase`를 Firebase IdToken 기반 로그인으로 전환

### Fixed
- `signInWithJWT` 시 이전 세션 PIN 캐시 클리어

## [1.3.12] - 2026-04-08

### Added
- 요청/응답 로깅

### Fixed
- API 에러 메시지가 누락되던 문제

## [1.3.11] - 2026-04-08

### Changed
- PIN 잠금 해제 시각에 초 단위 표시

## [1.3.10] - 2026-04-07

### Fixed
- 6자리 PIN 입력 실패 시 시도 횟수·잠금 정보가 표시되지 않던 문제
- `biometricFailed` 시 PIN 모달로 graceful fallback
- Withdraw 시 SessionExpired 오류

## [1.3.9] - 2026-04-07

### Fixed
- `savePassword` 기본 호출 시 기존 생체 설정이 덮어써지던 문제

## [1.3.8] - 2026-04-07

### Fixed
- dismiss 시 `UIHostingController`를 먼저 분리해 RN Yoga ↔ AutoLayout 무한 루프 방지

## [1.3.7] - 2026-04-07

### Changed
- 토큰·인증 실패를 `sessionExpired`로 통일하고 생체 설정 정리

### Fixed
- PIN 로딩 인디케이터 및 모달 레이아웃 높이 안정화
- `ModalController` dismiss 타이밍 및 PIN 시트 즉시 닫기

## [1.3.6] - 2026-04-06

### Added
- SignInAgain UseCase 및 API (CRS-8405)

## [1.3.5] - 2026-04-06

### Added
- 커스텀 숫자 키패드

### Changed
- PIN 잠금 표시 개선 및 모달 dismiss 타이밍 변경

### Fixed
- refresh token 만료 시 `sessionExpired` 반환 (CRS-8405)

## [1.3.4] - 2026-04-06

### Fixed
- iOS 18+ PIN 모달 dismiss 시 CPU 100% 점유 및 `userReject` 미전달

## [1.3.3] - 2026-04-06

### Fixed
- Google / Apple 로그인 반복 시 pending 되던 현상 (CRS-8392)

## [1.3.2] - 2026-04-03

### Changed
- `passwordCancelled` → `userReject`로 이름 변경

### Fixed
- PIN 잠금 시간 표시에 초 단위 추가 (HH:mm → HH:mm:ss) (CRS-8375)
- Apple 딥링크 콜백에서 Firebase ID Token을 올바르게 식별

## [1.3.1] - 2026-04-03

### Added
- 마이그레이션 시 다중 주소 생성을 위한 `maxIndex` 파라미터

### Removed
- `migrationSkipped` — 마이그레이션 skip은 `userRejected`를 사용

## [1.3.0] - 2026-04-01

### Added
- JWKS `kid` 불일치 시 키 로테이션 fallback

### Changed
- `CROSSxError` 모델을 Android SDK 에러 스펙과 정렬
- `SdkErrorMapper`로 백엔드 에러 매핑 일원화

## [1.2.9] - 2026-04-01

### Added
- `changePassword`, `exportMnemonic`, `exportPrivateKey` API
- 에러 코드 `-10032`, `PinLockInfo` / `VerifyPasswordResponse` 갱신

## [1.2.8] - 2026-03-30

보안 평가 리포트 기반 취약점 수정 및 JWKS 기반 JWT 서명 검증 구현.

### Security Fixes (P0–P3)
- **IOS-001**: `encrypt`/`decrypt`에 AES-GCM 실제 구현 추가
- **IOS-002**: JWT 구조 검증 강화 (sub/iss claim 유효성 검사) 및 JWKS 기반 서명 검증 구현 (graceful degradation)
- **IOS-005**: HMAC 키를 Keychain(StoragePort) 저장으로 전환
- **IOS-007**: 로그에서 email·state·provider PII 리다크션
- **IOS-010/011**: TokenStore 만료 처리 개선 및 세션 복원 시 JWT exp claim 파싱
- **IOS-012**: chainId path traversal 방어를 위한 형식 검증 추가
- **IOS-013/REVIEW-005**: NetworkError에서 서버 응답 본문 제거
- **IOS-015**: SignOut 시 Share-C 삭제 키 수정
- **IOS-016**: getMnemonic/getPrivateKey에 HMAC 서명 추가
- **IOS-017**: base64Decode의 위험한 UTF-8 fallback 제거
- **IOS-018**: Keychain accessibility를 `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly`로 강화
- **IOS-019**: PIN 재시도 시 2초 클라이언트 측 지연 추가
- **IOS-020**: `Log.isEnabled`를 NSLock 기반 thread-safe 접근으로 변경
- **IOS-021**: HMACKeyHolder `@unchecked Sendable` thread-safety 문서화
- **IOS-022**: BSC RPC URL에서 API 키(hex 접미사) 제거

### Added
- `JWK`, `JWKSet` 타입 (RFC 7517) — JWKS 기반 JWT 서명 검증 지원
- RS256 (`SecKeyVerifySignature`) / ES256 (`CryptoKit P256`) 서명 검증
- JWKS lazy fetch 및 메모리 캐싱

## [1.2.7] - 2026-03-30

`CROSSxPrivateSDK.changePassword`를 UI 포함/미포함 두 가지 타입으로 분리.

### Added
- `CROSSxPrivateSDK.changePassword(password:newPassword:)` — UI 없이 호출자가 비밀번호를 직접 전달하는 비밀번호 변경 API

### Changed
- 기존 `changePassword()` (파라미터 없음)는 그대로 PIN 팝업 UI를 표시하는 방식으로 유지

## [1.2.6] - 2026-03-27

`getUserInfo()`에 OAuth 제공자 고유 식별자(providerSub) 노출.

### Added
- `SDKUserInfoData.providerSub` — Google/Apple OAuth subject identifier 필드 추가
- `SDKUserInfo.providerSub` — 편의 접근자 추가

## [1.2.5] - 2026-03-27

민감 API에 HMAC 서명 미들웨어 추가, Share-C 기반 지갑 복구 API 신규, Create/Migrate 응답 변경.

### Added
- `POST /mnemonic/recover` — Share-C 기반 지갑 복구 API (`CROSSxPrivateSDK.recoverWallet(shareC:)`)
- HMAC-SHA256 서명 미들웨어 — `withdraw`, `recover`, `share-c`, `change-password` API에 `X-HMAC-Signature` 헤더 자동 포함
- `CROSSxPrivateSDK.init(sdk:hmacKey:)` — HMAC 키를 Private SDK 초기화 시 설정
- `HMACKeyHolder` — thread-safe HMAC 키 공유 홀더
- `CROSSxError.hmacSignatureMissing`, `.hmacSignatureInvalid`, `.hmacKeyNotConfigured` 에러 코드

### Changed
- `CreateWalletResponse`에서 `shareC` 필드 제거 (별도 `POST /mnemonic/share-c` 호출 필요)
- `MigrateWalletResponse`에서 `shareC` 필드 제거
- `SDKConfig`에서 `hmacKey` 제거 — Private SDK 전용으로 이동

### Breaking Changes
- `CROSSxPrivateSDK.init(sdk:)` → `CROSSxPrivateSDK.init(sdk:hmacKey:)` (hmacKey 파라미터 필수)
- `CreateWalletResponse.shareC`, `MigrateWalletResponse.shareC` 제거

## [1.2.4] - 2026-03-27

Android SDK API 통일을 위한 리네이밍 및 신규 API 추가.

### Added
- `signInWithCreate(provider:)` — 로그인 + 지갑 생성 원스텝 API
- `refreshToken()` — Access Token 수동 갱신 API
- `walletRpc(request:chainId:)` — 범용 JSON-RPC 호출 API
- `waitForTxAndGetReceipt(txHash:chainId:timeoutMs:pollIntervalMs:)` — Android 호환 Receipt 폴링
- `sendTransactionWithWaitForReceipt(...)` — Android 호환 전송 + Receipt 폴링
- `createWallet(migrateAutomatically:)` — 자동 마이그레이션 제어 파라미터 추가
- `SDKUserInfo.loginType` — 로그인 타입 필드
- `SDKUserInfo.addresses` — 지갑 주소 목록 필드
- `SDKUserInfo` 편의 접근자: `id`, `email`, `provider`, `accessToken`, `idToken`, `sub`
- `canUseBiometric()` — 기기 생체 인증 가용 여부 확인
- `isBiometricEnabled()` — 생체 인증 활성화 여부 확인
- `setBiometricEnabled(_:)` — 생체 인증 활성화/비활성화

### Changed
- `LoginProvider` → `SDKSignInProvider` 리네이밍
- `CROSSxTheme` → `SDKThemeMode` 리네이밍
- `CROSSxThemeConfig` → `SDKThemeTokens` 리네이밍
- `CROSSxThemeTokens` → `SDKColorOverrides` 리네이밍
- `PasswordStorePort`에 `isBiometricAvailable()`, `isBiometricEnabled()` 프로토콜 메서드 추가 (기본 구현 제공)

## [1.2.3] - 2026-03-26

- fix: track Derived/ files for CI build

## [1.2.2] - 2026-03-25

- fix: auto-generate TuistBundle+CROSSxCoreSDK.swift in CI

## [1.2.1] - 2026-03-24

- feat: add sessionExpired error for token/refresh expiry

## [1.2.0] - 2026-03-24

### Added
- `signInWithJWT()` — JWT 직접 로그인 및 만료된 access token 자동 갱신
- `savePin` / `setBiometricEnabled`, `biometricFailed` 에러 처리
- nonce claim 및 `sha256` 지원 (Core ports·types, adapters)

### Changed
- PIN UI·서명 트랜잭션 팝업 재설계 및 PIN 검증 강화
- `verifyPin` → `verifyRecoveryPin`으로 이름 변경

### Fixed
- 모달 연속 표시 시 race condition
- `withPasswordRetry`에서 operation 에러가 PIN 모달로 잘못 fallback 되던 문제
- non-iOS 빌드 및 XCFramework 빌드 오류

## [1.1.1] - 2026-03-23

### Added
- `checkWallet()` 공개 API

## [1.1.0] - 2026-03-20

비밀번호 시스템 도입 및 `CROSSxPrivateSDK` 신설.

### Added
- `CROSSxPrivateSDK` — 니모닉/개인키 조회, 비밀번호 변경, 탈퇴
- 비밀번호 시스템 (`PasswordStorePort`, `KeychainPasswordStoreAdapter`, `PasswordPresenter`) 및 동의 화면
- `POST /mnemonic/verify-pin` API, mnemonic/migrate PIN 시도 횟수 제한(`-10027`)
- `createWallet`에 `migrateAutomatically` 옵션

### Changed
- 마이그레이션 플로우 개선 (verifyPin → 비밀번호 설정 → migrate)
- 탈퇴 API를 `CROSSxPrivateSDK` 전용으로 제한
- embedded-wallet-gateway API 변경 반영
- Figma 컬러 토큰 적용

### Fixed
- withdraw 비밀번호 모달을 API 호출 중에도 유지하고 오류를 인라인 표시

## [1.0.1] - 2026-03-13

### Added
- SDK 다국어(i18n) 지원 인프라
- `selectWallet()` API 및 지갑 선택 모달 (`currentAddress` 파라미터, selected 배지)

### Changed
- `CrossWebAuthKit`을 독립 하위 패키지로 분리 (iOS 13 지원)
- `getUserInfo` 응답 구조 개선 및 OAuth state CSRF 방어 강화
- 내부 로그·메시지 한국어 → 영어 전환
- `scripts/tag-release.sh` 도입 — 태그 push 전 `swift build` · `swift test` 자동 실행

## [1.0.0] - 2026-03-09

최초 공개 릴리즈. OAuth 인증과 Embedded Wallet 기능을 제공합니다.

### Added
- `ChainMeta` 통합 모델 및 TTL 기반 체인 캐시

### Changed
- Gateway RPC 프록시를 직접 RPC 호출로 전환
- 블록체인 숫자 처리를 `UInt64` → `Decimal`로 전환해 오버플로우 방지

### Fixed
- 로그인 시트의 Terms/Privacy 링크를 외부 브라우저로 열도록 변경

