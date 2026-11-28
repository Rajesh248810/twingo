# Checkout — Official Toing App

## Checkout Flow
1. Sync items & delivery address via `POST https://www.swiggy.com/api/v2/cart/client/update` (`ICheckoutClientCartApi`).
2. Fetch Juspay customer auth token via `GET https://payments.swiggy.com/api/v3/juspay/get-customer-auth-token` (`IPaymentV2Api`).
3. Complete payment via Juspay SDK (`assets/juspay/`).
4. Confirm order via `POST https://payments.swiggy.com/api/v2/order/confirm?order_id={orderId}&retry_attempt={n}` (`IPaymentApi`).
