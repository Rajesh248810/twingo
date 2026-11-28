# Authentication Flow — Official Toing App (`in.swiggy.android.toing` v4.122.0)

## Required Headers (All Requests)
Injected by `in.swiggy.android.network.interceptors.t` & `u.java`:
```http
user-agent: Swiggy-Android
x-channel: toing-app
category: food
app-version: 4.122.0
version-code: 1895
os-version: 17
pl-version: 148
x-aws-waf-token: <AWS WAF Mobile SDK Token>
tid: <JWT Session Token>
sid: <Session ID>
```

## 1. Check Mobile (`GET https://profile.swiggy.com/api/v2/app/login_check?mobile=9876543210`)
- Source: `in.swiggy.android.tejas.apiServices.h`

## 2. Request OTP
- **SMS OTP:** `GET https://profile.swiggy.com/api/v3/app/sms_otp?mobile={mobile}` (`IRequestOtpApi`)
  - Returns fresh `tid` and `sid` in response headers.
- **WhatsApp OTP:** `POST https://profile.swiggy.com/api/v3/app/whatsapp_otp` (`IRequestOtpApi`)
- **Call Verification:** `POST https://profile.swiggy.com/api/v3/app/request_call_verification` (`IRequestOtpApi`)

## 3. Verify OTP (`POST https://profile.swiggy.com/api/v3/app/login/verify?otp_source=Sms-manual`)
- Source: `in.swiggy.android.tejas.feature.auth.api.IOtpVerifyApi`
- Headers: `manufacturer`, `model-name`, `tid`, `sid`, `x-aws-waf-token`
- Body:
```json
{
  "mobile": "9876543210",
  "otp": "123456",
  "deviceId": "747adecfbad99360"
}
```
- Returns authenticated `tid` JWT in JSON (`data.tid`) and/or response headers.

## 4. Signup (New Users) & Logout
- **Signup:** `POST https://profile.swiggy.com/api/v3/app/signup` (`ISignUpApi`)
- **Logout:** `POST https://profile.swiggy.com/api/v1/app/logout` (`h.java`)
