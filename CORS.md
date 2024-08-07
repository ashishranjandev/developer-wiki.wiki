## What is the common issue?

Developer is trying to access the API from his front‑end application, but is getting an error. When he makes a request to the API, he gets an error that access has been blocked by CORS policy. No Access‑Control‑Allow‑Origin headers are present. 
This issue is happening because the **server is not configured to allow requests from origins other than the one that is hosted.** When our browser makes the request to the server, it sees that the server hasn't been configured to allow the requests, so it prevents us from accessing the response. If we looked into the Network tab, the request comes through without any errors, but if we try to look into the response, we can't view it.



## Why it is happening?

**This is a browser preventing us from accessing that information.** 
This limitation is called **same origin policy**. It's a rule enforced by browsers which controls access to data between web applications. If a web application isn't configured to allow access to request from origins that we're making there, the browser will not allow us to access the result, or, in some cases, it will not allow us to make the request.

## Why Browser have this security check?

Without same origin policy, any web page would have access to the DOM of other pages. This would let it access potentially sensitive data from other web pages, as well as perform actions on them without user consent.

Let's say you browse a malicious website while at the same time you are logged in on your bank account. Without same origin policy, the malicious website could make authenticated calls using your cookies that were created for your bank site, even though it does not have access to them. This happens because browsers automatically attach any cookies bound to your bank's domain when a call is made to it. If the HTTP calls were restricted to the same origin, then this will not allow calls from other websites and prevent hackers from doing cross‑site request forgeries. 

**An origin is defined as a combination of a protocol, domain, and port.**

## How this could be solved?

HTTP mechanism that utilizes HTTP headers to define origin permissions. Via these CORS headers, the server can inform the browser that it's okay to allow access to some or all origins based on your configuration. The browser will read the CORS headers, and if our origin is part of these allowed origins, it will give us access to the response. 

when we have web clients that need to access APIs that are not on the same origin, in these cases we need to loosen the tight grip of same origin policy to allow our web clients access. That's where **cross‑origin resource sharing comes into play, or CORS.**