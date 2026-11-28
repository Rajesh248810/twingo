# Session Management — Official Toing App

## Tokens Used
- `tid`: Signed HS256 JWT containing `session_data`, `sid`, `sub`, `user_id`, `iat`, `exp`.
- `sid`: Session identifier returned alongside `tid` in response headers (`user_sid` / `sid`).
- `x-aws-waf-token`: AWS WAF Mobile SDK (`assets/com/amazonaws/waf/mobilesdk/...`) attestation token.

## Session Endpoints (`IOzoneApi` & `IFnaApi`)
- **Refresh Token:** `POST https://profile.swiggy.com/v1/token/refresh`
- **Sign In With TID:** `POST https://profile.swiggy.com/v1/accounts/signInWithTID`
- **Device Session Fingerprint:** `POST https://tns.swiggy.com/api/fraudnabuse/v1/fact/device-session/fingerprint`
