Retailer's API Specification
Implementation requirements

Following are the minimum requirements for a retailer to implement this API.

Secure connection

GSN requires a secure connection from client applications implementing this API. To this end, retailers must work with GSN to

    establish a HTTPS connection between the client application and GSN, and
    obtain an application client ID and secret/password.

The above credentials are used in all requests to authenticate the client, and the retailer is responsible to ensure that only authorized persons and applications use these credentials.

    since client id and secret grant access to all of retailer's profile, this should always be server-to-server communication
    and should never be use or expose to browser

The following are scenarios of server-to-server application.

    some automated/scheduled task running on the Retailer's server
    server-side code on the Retailer's API or Website
    server-side code that proxy the user from the Retailer's site to the API

For client-side API or browser's integration, please see GSN to obtain instruction on our client-side SDK Product. GSN does provide single sign-on and client-side SDK to support Retailer's client-side requirements.
Assumptions

    GSN may change this specification as new technical and/or business needs emerge. Such changes could include new formats and fields, as well as changes to the purpose, data type, and precision of existing fields. While GSN will make every attempt to communicate forthcoming changes and to maintain backward compatibility, retailers should use defensive coding techniques to avoid breaking client applications on simple order changes or additions of new attributes.

    This document provide supplemental information for methods commonly used by Retailers. It does not list all the methods defined in the API. For additional information, please refer to the Full API Documentation link at the end of this document.

Global Errors

HTTP Errors

    400 - API will generally return this code whenever there is an error with an accompanying message.
    401 - error usually when API failed to validate the provided access token.
    409 - this may happen if you make too many calls within a second. In order to provide the best services for all our Retailers, GSN implement Denial of Service (DOS) throttling on our API by IP Address. It is a very generous number so please use defensive coding to avoid running into this issue. Your code can inspect the following response headers to manage your calls:
        RateLimit-Limit: the rate limit ceiling for that given request
        RateLimit-Remaining: the number of requests left for the window

Authentication

    Generate Access Token - how to obtain a token.
    Refresh Access Token - how to refresh a token.

All API resources described below require both "access_token" and "site_id" to be pass into the header.

    "access_token" is the token obtain from authentication logic described in the documentation above.
    "site_id" is the GSN Retailer's ID or "client_id". Through, some method may not require this value because it may already require the value to be pass into the URL, it is recommended to always pass this value.

Profile

    List Profile - how to list all profile IDs modified since a particular date.
    Get Profile by Id - how to get profile info with a profile Id.
    Update Existing Profile - how to update existing profile.

Shopping List

    Get all Shopping Lists - how to get all shopping list belonging to a particular profile.
    Create New List - how to create a new shopping list and make it the Profile's current list.
    Add or Update Items on a List - how to create or update items on a list.
    In order to add item to the current list, you must get the latest Profile's shopping list. This is either by using the "Get all Shopping Lists" method and get the highest Id or create a new list. Then use this shopping list id in combination with "Create or Update items on a list" method.

Store

    List Stores with Info - how to get all store info for a Retailer. This is also the method to retrieve "store_id" required on other methods on the API.
    Get Store Content - how to get a store primary contents for a Retailer.

Glossary

    "access_token" - the token obtain from authentication and is required in the header of all API resources.
    "refresh_token" - a single-use key to request token without requiring the "client_secret".
    "client_secret" - this key is provided by Brick for initial request of the access token. Retailer must contact Brick to obtain this key.
    "client_id" - also known as Banner/Retailer's ID or "site_id". This is a Brick ID that identify a Banner.
    "site_id" - see "client_id" above.
    "profile_id" - also known as Profile Id. This is use to access a retailer user profile.
    "store_id" - the Brick unique identify for a store. This value should be retrieve from List method on the Store API resource.

Examples

    CSharp - https://github.com/gsn/ClientApiDoc/tree/master/Examples/csharp
    PHP - https://github.com/gsn/ClientApiDoc/tree/master/Examples/php
    NodeJS - coming soon...
