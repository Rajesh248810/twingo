# Cart & Coupons — Official Toing App

## Cart Management (`ICheckoutClientCartApi`, `apiServices/a.java`)
- **Update Cart & Get Bill:** `POST https://www.swiggy.com/api/v2/cart/client/update`
- **Check Totals (Guest/MRO):** `POST https://www.swiggy.com/api/v2/cart/client/check_totals`
- **Clear Cart:** `DELETE https://www.swiggy.com/api/v2/cart/client/flush`
- **Cross-Sell Recommendations:** `POST https://disc.swiggy.com/api/v1/json/layout-section/CROSS_SELL`

## Offers & Coupons (`IOfferV2API`, `IOffersApi`)
- **List Offers / Coupons (v2):** `GET https://disc.swiggy.com/api/v2/offer/json`
- **Apply / Evaluate Offer:** `POST https://disc.swiggy.com/api/v1/offer`
