Below are some commonly used API resources to pull store content from GSN.
List Stores with Info

Returns all the active stores for a specific Site/Banner.

GET [base_URL]/store/List/{siteId}

Request parameters

    siteId - the site_id

Request headers

    access_token - the access token

Additional reference: https://clientapi.gsn2.com/Help/Api/GET-api-v1-store-List-siteId
Get Store Content

In one call, returns the most common data for a specific Store. This includes circulars, coupons, categories, inventory categories, brands, and more.

GET [base_URL]/store/AllContent/{storeId}

Request parameters

    storeId - the store id returned from the List stores method.

Request headers

    access_token - the access token
