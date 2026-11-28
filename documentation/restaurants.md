# Food, Restaurants & Menu — Official Toing App

## Discovery & Listing (`IDiscoveryJsonApi`, `ILandingAPI`)
- **Launch Config & Feed:** `POST https://disc.swiggy.com/api/v2/launch`
- **Home Feed:** `GET https://disc.swiggy.com/api/v2/home/json` (or `/api/v2/home` protobuf)
- **Restaurant Collection:** `POST https://disc.swiggy.com/api/v3/collection/restaurant/json/{collectionId}`
- **Favourites:** `POST https://disc.swiggy.com/api/v1/json/favourites`

## Search (`ISearchResultsJsonApi`, `ISearchSuggestionsJsonApi`)
- **Auto-Suggest:** `POST https://disc.swiggy.com/api/v1/json/auto-suggest/{tabId}` (e.g., `tabId=FOOD`)
- **Search Results:** `POST https://disc.swiggy.com/api/v3/json/search/{tabId}`
- **Dish Add More Options:** `POST https://disc.swiggy.com/api/v3/json/search/dish-add`

## Menu (`IMenuListingAPI`, `IOldOutletSelectorApi`)
- **Menu Listing:** `POST https://disc.swiggy.com/api/v2/menu/{restaurantId}`
- **Dynamic Menu:** `POST https://disc.swiggy.com/api/v2/dynamicmenu/{restaurantId}`
- **Static Menu:** `GET https://disc.swiggy.com/api/v2/staticmenu/{restaurantId}`
- **Search Within Menu:** `POST https://disc.swiggy.com/api/v1/menu/search/json`
- **Other Outlets:** `GET https://disc.swiggy.com/api/v4/restaurant/otheroutlets/{restaurantId}`
