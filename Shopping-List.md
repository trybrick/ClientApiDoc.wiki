Below are some commonly used API resources to interact and tightly integrate with a Profile's shopping list.
Get all Shopping Lists

Returns all the shopping lists for a specific profile in descending order by id. The highest shopping list id is the current shopping list.

GET [base_URL]/shoppinglist/List/{profileId}

Request parameters

    profileId - the profile_id

Request headers

    access_token - the access token
    site_id - the client_id

Additional reference: https://clientapi.gsn2.com/Help/Api/GET-api-v1-shoppinglist-List-profileId
Create New List

Use this method to create a new list and make it the Profile's current shopping list. Since you are directly accessing the API, the User will see this as their current shopping list the next time they log into the site or on a Mobile device.

POST [base_URL]/shoppinglist/Create/{profileId}

Request parameters

    profileId - the profile_id

Request headers

    access_token - the access token
    site_id - the client_id

Additional reference: https://clientapi.gsn2.com/Help/Api/GET-api-v1-shoppinglist-List-profileId
Add or Update Items on a List

Add or update item(s) on an existing shopping list.

POST [base_URL]/shoppinglist/SaveItems/{shoppingListId}

Request parameters

    shoppingListId - the shopping list id
    items - array of shopping list items

Each item can have the following values:

    "Id": (optional) null to add or create new item, otherwise the existing item id to update
    "ShoppingListId": (required) the shopping list id
    "ItemId": (optional) GSN id uniquely identify this item
    "ItemTypeId": (required) use 7 if not coming from GSN
    "Quantity": (optional) integer value default to 1 if not provided
    "CategoryId": (optional) null if not provided
    "Description": (required) description of the item
    "Weight": (optional) decimal value
    "Comment": (optional) custom comment on the item
    "IsVisible": (required) send true to display
    "IsActive": (required) send true to make active
    "BrandName": (required) should always provide a brand name
    "AdCode": (optional) if calling from a Partner's site, this field required a string value that uniquely identify this item.
    "IsCoupon": (optional) 
    "ShelfId": (optional)

Request headers

    access_token - the access token
    site_id - the client_id
    profile_id - the profile id
