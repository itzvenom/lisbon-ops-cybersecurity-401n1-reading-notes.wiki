## Explain how Burp Suite allows us to analyze web application traffic.

In the same way OWASP ZAP intercepts traffic through a proxy Burp Suite does the same, it redirects all traffic through Burp Suite through a proxy that captures all traffic, logs it and intercepts it if needed for the user to be able to edit it before sending it to the Web Server.

Intercepting HTTP requests and responses to and from a web application. Allows us to inspect, modify, replay, and fuzz requests.

## What does the Repeater tool allow us to do with requests?

The repeater tool on Burp Suite allows the user of the application to edit the requests before sending it to the Web Server like explained in the above question.

- Send individual HTTP requests to the server and view the response
- Modify aspects of the request (like parameters, headers, etc.) and resend it to see how the server responds
- Replay the same request multiple times in an automated fashion

## Why might this be a useful tool for an attacker?

- It allows you to manipulate input parameters to identify vulnerabilities like SQL injection, cross-site scripting, etc. By manipulating parameters and observing the responses, you can determine how robust the application's input validation is.

- It can help in fuzzing the application by sending many similar requests with different input to identify errors or unexpected behaviour.

- Repeating the same request multiple times can allow you to probe for vulnerabilities related to state management and session handling.

## Things I want to know more about