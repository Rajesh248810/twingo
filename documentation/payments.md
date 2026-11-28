# Payments — Official Toing App

## Juspay & UPI (`IPaymentApi`, `IPaymentV2Api`, `IInAppUPIApi`, `IDashPaymentApi`)
- **Juspay Auth Token (v3):** `GET https://payments.swiggy.com/api/v3/juspay/get-customer-auth-token`
- **Juspay Wallets Token (v2):** `GET https://payments.swiggy.com/payment/presentation/api/juspaywallets/v2/getCustomerAuthToken` (Header: `tenant`)
- **Confirm Transaction Callback:** `POST https://payments.swiggy.com/api/v1/payment/presentation/client/callback/confirmTransaction`
- **In-App UPI Update:** `POST https://payments.swiggy.com/payment/presentation/v1/inappupi/update`
- **Delete Saved VPA:** `DELETE https://payments.swiggy.com/payment/presentation/api/v1/upi/delete?vpa={vpa}`
- **Delete Saved Card:** `POST https://payments.swiggy.com/api/v1/cards/juspay`
- **Paytm Wallet Balance / SSO:** `GET /api/v1/user/paytmwallet/check_balance`, `GET /api/v1/user/paytmwallet/sso_token`
