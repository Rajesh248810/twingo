# User Profile, Preferences & Addresses — Official Toing App

## Profile (`IProfileApi`, `h.java`, `IUserConsentAPI`)
- **Get Profile (v4):** `GET https://profile.swiggy.com/api/v4/user/profile?silentSession=false&optionalKeys=`
- **Update Profile:** `PUT https://profile.swiggy.com/api/v1/user/profile`
- **Verify Mobile Update:** `PUT https://profile.swiggy.com/api/v1/user/mobile/otpverify`
- **Get Consent:** `GET https://profile.swiggy.com/api/v1/getUserConsent`
- **Update Consent:** `PUT https://profile.swiggy.com/api/v1/userConsent`
- **Delete Account Check:** `GET https://profile.swiggy.com/api/v1/delete/user_check`

## Saved Addresses (`IAddressMapsJsonApi` / `IAddressMapsProtoApi`, `IRecommendsApi`, `ISwiggyPlacesSearchAPI`)
- **List All Addresses:** `GET https://maps.swiggy.com/addresses/v1/all?client_id=android-consumer-app`
- **Create / Update Address:** `POST` / `PUT https://maps.swiggy.com/addresses/v1`
- **Reverse Geocode / Recommend:** `GET https://maps.swiggy.com/address/recommend`
- **Place Autocomplete:** `GET https://maps.swiggy.com/place/autocomplete`
- **Share Address Link:** `GET https://maps.swiggy.com/getlink/v1` (`IAddressDeepLinkApi`)
