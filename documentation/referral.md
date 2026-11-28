# Referral — Official Toing App

## Claim / Reveal Referral (`IGiftRevealApi`)
- **Endpoint:** `POST https://profile.swiggy.com/api/v1/referral/reveal`
- **Payload (verified in `newfile.py` & `IGiftRevealApi.java`):**
```json
{
  "campaign_id": "ToingCampaign",
  "referral_code": "113CEF81"
}
```

## Referrer & Eligibility Endpoints (`IReferralApi`, `IGiftIntrigueApi`)
- **Check Eligibility:** `GET https://profile.swiggy.com/api/v1/referrer/check`
- **Referral Landing:** `POST https://profile.swiggy.com/api/v2/referrer/landing` (also `v1`)
- **Pre-Reveal Intrigue:** `POST https://profile.swiggy.com/api/v1/referral/intrigue`
- **Contact Sync Referral:** `POST https://profile.swiggy.com/api/v1/referrer/contact`
- **Renew Expiry Coupon:** `POST https://profile.swiggy.com/api/v1/referral/validity` (Header: `incentiveId`)
