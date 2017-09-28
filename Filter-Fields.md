##### Filter Fields
A number of fields are available to use from the requests within your filters. These are listed below.

Request - The request body.

RequestHeaders - The request line and associated headers.

Response - The response body.

ResponseHeaders - The status line and associated headers

Number - Item table number, note this may change as old requests are deleted.

Tool - Tool name [Target,Proxy,Spider,Scanner,Intruder,Repeater,Sequencer]

Host - Host and Protocol (similar to the Proxy tab)

Method - HTTP request method

Url - Destination relative URL

Path - Destination relative filepath

Query - Query string used in GET requests

Params - Indicates whether or not the request has GET or POST parameter(s) [True, False]

Status - Numerical response code

ResponseLength - Length of response

MimeType - MIME / Response content type specified in header

UrlExtension - Target page extension 

Comment - Editable comment

IsSSL - Indicates whether or not the HTTP protocol is HTTPS [True, False]

NewCookies - Shows any new cookies in the response 

RequestTime - Date and time of inital request (as received by burp)

ResponseTime - Date and time of receiving the response (as received by burp)

ListenerInterface - Shows the proxy listener interface for proxied requests

ClientIP - Shows the client IP address when using the Proxy tab

ResponseContentType - Shows the content-type header in the response

InferredType - Shows the content type which was inferred by Burp [HTML,SCRIPT,PNG,GIF,...] via http message content

HasQueryStringParam - Indicates whether or not the request has any querystring parameters [True, False]

HasBodyParam - Indicates whether or not the request contains any POST parameters [True, False]

HasCookieParam - Indicates whether or not the request has any Cookie parameters [True, False]

SentCookies - Shows the cookies which was sent in the request

UsesCookieJar - Compares the cookies with the cookie jar ones to see if any of them in use [Yes, No, Partially]

Protocol - Shows the request protocol

Hostname - Shows the request host name

TargetPort - Shows the target port number

RequestContentType - Shows the request content-type header

Referrer - Shows the referer header

RequestLength - Shows the request body length

HasSetCookies - Indicates whether or not the response contains the set-cookie header

Regex1Req - Custom regular expression for request header/body

Regex2Req - Custom regular expression for request header/body

Regex3Req - Custom regular expression for request header/body

Regex4Req - Custom regular expression for request header/body

Regex5Req - Custom regular expression for request header/body

Regex1Resp - Custom regular expression for response header/body

Regex2Resp - Custom regular expression for response header/body

Regex3Resp - Custom regular expression for response header/body

Regex4Resp - Custom regular expression for response header/body

Regex5Resp - Custom regular expression for response header/body