Wether GSN host the profile or the Retailer host their own user's profile, GSN profile API provide the ability for Retailers to access and sync user's profile with us.
List Profile

Returns a list of registered profile IDs that were modified since a specific date-time.

GET [base_URL]/profile/GetAllProfileIdCreateOrUpdatedSince/{siteId}?searchDate=CentralDateTime

Request parameters

    siteId - the client_id
    searchDate - DateTime value is based on Central (CST) timezone.

Request headers

    access_token - the access token

Additional reference: https://clientapi.gsn2.com/Help/Api/GET-api-v1-profile-GetAllProfileIdCreateOrUpdatedSince-siteId_searchDate
Get Profile by Id

GET [base_URL]/profile/By/{id}

Request parameters

    id - the profile id.

Request headers

    access_token - the access token
    site_id - the client_id

Additional reference: https://clientapi.gsn2.com/Help/Api/GET-api-v1-profile-By-id
Update Profile

POST [base_URL]/profile/Update

Request parameters

    value - the JSON object that contain profile info. The Id property of this object is ignored. Instead, the profile_id is required in the header. See additional reference below.

Request headers

    access_token - the access token
    site_id - the client_id
    profile_id - the profile id to update
