# ai-gateway

#my understanding

API GATEWAY: the main objective of the api gateway is acts as a intermediate between frontend(browser) and backend.In traditional days developers build monolithic 
applictaions which requires single api request and when it comes to latest technology instead of building single application developers split into micro services..so if api gatewate way is not implemented...each service contains individual ports and passing them to the client for all the time requires api call and security will be low...so inorder to overcome we use api gateway so that every microservices url ports are kepyt in the api gateway and it handles the every api request...
it enourages SSL termination
imporoves authenticayion...comparison: if we build micro services without api gatway each services should contains SSL termination with authentivcation but when api gateway is implemented , it stores SSL termination and authentication which reduces the code duplication....

REVERSE-PROXY: it is an entry point and similar to api gateway ....in simple words the server which acts as an intermediate that handles api request and sends to backend and again tjhe processed request that is called response is shared to intermediater and that response is shared to the client by the help of middleman..and he is called as reverse proxy
