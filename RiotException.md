In the `Constants` folder in `riot`, a class `RiotException` is defined. These are the various HTTP Status Codes returned by the API.
# Codes

## NoException
**Value:** 200  
**Explanation:** Applies to all methods; if returned, the API call was done successfully

## Good
**Value:** 200  
**Explanation:** This is the same as NoException (which is more logical a variable name), but Good is the HTTP Status

## BadRequest
**Value:** 400  
**Explanation:** the API call is not made correctly (e.g. a method that doesn't exist)

## AccessDenied
**Value:** 401  
**Explanation:** You do not have access to this method; usually caused by a missing API key

## NotFound
**Value:** 404  
**Explanation:** The call yielded no results; the query could not be found

## RateLimitExceeded
**Value:** 429  
**Explanation:** You have made too many calls to the API; your API key is temporarily locked out until you are within your limit

## InternalServerError
**Value:** 500  
**Explanation:** There was an error made processing the query not reflected above. Trying again should fix this.

# ServiceUnavailable
**Value:** 503  
**Explanation:** The method is no longer valid.
