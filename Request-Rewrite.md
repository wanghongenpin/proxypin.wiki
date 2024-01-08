**Request and response content can be modified by rewriting rules. Currently, rewriting supports 5 types, namely replace request, replace response, modify request, modify response, and redirect。**

<img width="795" alt="image" src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/c5b9a394-572d-4ece-b453-ff45f6bb155d">

### Create rules
 You can enter the request rewrite menu and create a new rule in the request rewrite window. You can also quickly create a rewrite rule by clicking on the rewrite icon in the packet capture details message body.

<img width="780" alt="image" src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/33f529c4-c3c1-4535-b268-f8085a71f1c7">

### Replace Response
 This rewriting behavior represents the overall replacement of response data, supporting replacement parts: status code method, response header, and response body.

### Modification request
Compared to the replacement request behavior, the modification request provides a more detailed modification strategy. For example, deleting query parameters and regularly replacing the content of the request body.   

Give an example. We would like to modify the value of name to 345 with the following request parameters, but keep the other parameters unchanged.  
https://example.com?name=123&age=32

<img width="566" alt="image" src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/748d07fe-0dd2-4f10-b47d-934bbd304ae5">

If it's a bit more complicated, we don't know the specific value of the key, but we still want to replace it with 345. We can use a regular expression:

<img width="359" alt="image" src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/1955d19b-5c5a-4128-96e0-96d87435d525">

A request can create and apply multiple modification rules, which we can manage in a list.

<img width="565" alt="image" src="https://github.com/wanghongenpin/network_proxy_flutter/assets/24794200/c9ec4b62-fcdb-41e9-8a95-c81000f96ca0">

