# Official Toing App — Complete API Book (`in.swiggy.android.toing` v4.122.0)

> **Source:** Static JADX decompilation of official Play Store/APKPure APK `in.swiggy.android.toing` (v4.122.0, `versionCode: 1895`, 28,567 classes, 124 Retrofit interfaces, 275 endpoints) + verified live flow from `newfile.py`.

---

## Key Architectural Discovery

The official **Toing** app (`in.swiggy.android.toing`) is built on Swiggy's unified Android codebase and routes all requests to **Swiggy's production microservices** with Toing-specific channel headers injected by OkHttp interceptor `in.swiggy.android.network.interceptors.t`:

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

---

## Base Domains Discovered

| Domain | Purpose |
|---|---|
| `https://profile.swiggy.com` | Authentication (SMS/WhatsApp/Call OTP), User Profile, Referral, App Settings |
| `https://disc.swiggy.com` | Home Discovery, Restaurant Search, Menu, Offers, Scratch Cards, Live Tracking |
| `https://maps.swiggy.com` | Saved Addresses, Place Autocomplete, Reverse Geocoding |
| `https://payments.swiggy.com` | Juspay SDK Auth, UPI/Wallet Payments, Order Confirm, Refunds |
| `https://www.swiggy.com` | Cart Sync (`client/update`), Order History, Order Cancel, Help Center |
| `https://tns.swiggy.com` | Trust & Safety / Device Fingerprinting |
| `https://spns.swiggy.com` | Push Notifications & Transactional Analytics |

---

## 28/28 Checklist Coverage

| Category | Item | Official Endpoint | Source Interface |
|---|---|---|---|
| **Authentication** | Login | `GET /api/v2/app/login_check` | `h.java` |
| | OTP request & verify | `GET /api/v3/app/sms_otp`, `POST /api/v3/app/login/verify` | `IRequestOtpApi`, `IOtpVerifyApi` |
| | Session lifecycle | `POST /v1/accounts/signInWithTID` | `IOzoneApi` |
| | Token expiration | `POST /v1/token/refresh` | `IOzoneApi` |
| | Logout | `POST /api/v1/app/logout` | `h.java` |
| **User Management** | User profile | `GET /api/v4/user/profile`, `PUT /api/v1/user/profile` | `IProfileApi`, `h.java` |
| | Saved addresses | `GET /addresses/v1/all`, `POST /addresses/v1` | `IAddressMapsJsonApi` |
| | Account preferences | `GET /api/v1/getUserConsent`, `PUT /api/v1/userConsent` | `IUserConsentAPI` |
| **Referral & Rewards** | Referral information | `POST /api/v2/referrer/landing`, `POST /api/v1/referral/intrigue` | `IReferralApi`, `IGiftIntrigueApi` |
| | Referral eligibility | `GET /api/v1/referrer/check` | `IReferralApi` |
| | Claim workflow | `POST /api/v1/referral/reveal` | `IGiftRevealApi` |
| | Reward balance / cards | `POST /api/v1/scratch-card/assign`, `POST /api/v1/scratch-card/unlock` | `IRewardOfferApi` |
| | Reward history / validity | `POST /api/v1/referral/validity`, `GET /api/v1/landing-page/POST_SIGNUP` | `IReferralApi`, `IGiftRevealPostSignupApi` |
| **Food & Restaurants** | Restaurant listing | `POST /api/v2/launch`, `GET /api/v2/home/json` | `IDiscoveryJsonApi` |
| | Search | `POST /api/v3/json/search/{tabId}`, `POST /api/v1/json/auto-suggest/{tabId}` | `ISearchResultsJsonApi`, `ISearchSuggestionsJsonApi` |
| | Menu | `POST /api/v2/menu/{restaurantId}`, `POST /api/v2/dynamicmenu/{restaurantId}` | `IMenuListingAPI` |
| | Product details | `POST /api/v1/menu/search/json`, `GET /api/v4/restaurant/otheroutlets/{id}` | `IMenuListingAPI`, `IOldOutletSelectorApi` |
| **Cart & Checkout** | Cart management | `POST /api/v2/cart/client/update`, `DELETE /api/v2/cart/client/flush` | `ICheckoutClientCartApi` |
| | Coupon validation | `GET /api/v2/offer/json`, `POST /api/v1/offer` | `IOfferV2API`, `IOffersApi` |
| | Delivery charges / totals | `POST /api/v2/cart/client/check_totals` | `ICheckoutClientCartApi` |
| | Checkout | `POST /api/v2/cart/client/update` + `POST /api/v2/order/confirm` | `ICheckoutClientCartApi`, `IPaymentApi` |
| **Orders & Payments** | Payment status | `GET /api/v3/juspay/get-customer-auth-token`, `POST .../confirmTransaction` | `IPaymentV2Api`, `IDashPaymentApi` |
| | Order confirmation | `POST /api/v2/order/confirm` | `IPaymentApi` |
| | Order tracking | `POST /api/v2/json/track/card`, `POST /api/v1/json/poll-widgets` | `track/v4/api/c.java` |
| | Order history | `GET /api/v1/json/account/orders` | `IOrderHistoryJsonAPI` |
| | Cancellation & refunds | `PUT /v1/cancel-only/order/{orderId}`, `GET .../refundStatus` | `ICancelOnlyApi`, `IRefundDetailsApi` |
| **App Services** | App configuration | `POST /api/v1/config/settings`, `POST /api/v1/config/preLaunch` | `ISettingsApi`, `IPreLaunchAPI` |
| | Serviceability | `GET /api/v1/location_based_features` | `ILocationBasedFeatureAPI` |
| | Notifications | `GET /api/v2/fetchNotification`, `POST /analytics/transactional/device/add/` | `nudgeFramework`, `ISpnsApi` |
| | Customer support | `GET /api/v4/help/conversations`, `GET /api/v2/help/issues` | `IChatV2Api`, `IOrderHelpAPI` |

---

## Files Included

- [`openapi.yaml`](./openapi.yaml) — OpenAPI 3.1 spec
- [`postman_collection.json`](./postman_collection.json) — Importable Postman collection with all Toing headers pre-configured
- [`environments/sandbox.json`](./environments/sandbox.json) — Postman environment
- [`documentation/`](./documentation/) — Detailed guides per module
