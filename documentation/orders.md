# Orders, Tracking, Cancellation & Refunds — Official Toing App

## Order History (`IOrderHistoryJsonAPI`, `IOrderHistoryProtoAPI`)
- **List Orders:** `GET https://www.swiggy.com/api/v1/json/account/orders?order_count=10&order_id={lastOrderId}`

## Live Tracking (`in.swiggy.android.track.v4.api.c`)
- **Track Card:** `POST https://disc.swiggy.com/api/v2/json/track/card`
- **Poll Widgets:** `POST https://disc.swiggy.com/api/v1/json/poll-widgets`
- **Get Widgets:** `GET https://disc.swiggy.com/api/v1/widgets`

## Order Editing (`IEditOrderApi`)
- **Edit Order / Delivery Instructions:** `POST https://www.swiggy.com/api/v4/order/edit`

## Cancellation & Refunds (`ICancelOnlyApi`, `IRefundDetailsApi`)
- **Cancel Order:** `PUT https://www.swiggy.com/v1/cancel-only/order/{orderId}`
- **Refund Status:** `GET https://payments.swiggy.com/checkout-service/external/order/{orderId}/refundStatus`
- **Acknowledge Refund:** `PATCH https://payments.swiggy.com/user/v1/transactions/refunds/ack`
- **Active Refunds Count:** `GET https://payments.swiggy.com/user/v1/transactions/refunds/active/count`
