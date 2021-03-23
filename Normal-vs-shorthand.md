The HTTP Client has various methods for invoking a HTTP request, e.g. `client.get(url, options)`, `client.post(url, body, options)`. When you call these methods, it will return a HippityResponse which contains the various response properties, e.g. status, headers and body. The only reason the request may throw when using the normal methods is if a HTTP Connection could not be established - e.g. the domain name could not be resolved, the users internet connection was lost or the SSL certificate could not be validated.

It's common for it to not really matter what the response was, as long as it is considered a "success", i.e. the status code >= 200 and < 400. Hippity provides shorthand alternative methods for this - `client.$get(url, options)` or `client.$post(url, body, options)`.

| Scenario      | Normal result | Shorthand result |
| ----------- | ----------- | -- |
| Response is successful      | Returns an object with the response status, headers and body. Response.success === true       | Returns the response body |
| Response indicates an error   | Returns an object with the failing status, any response headers and body. Response.success === false        | Throws an error |
| HTTP Connection could not be established | Throws an error | Throws an error |