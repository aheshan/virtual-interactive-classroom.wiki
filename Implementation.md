Basically this project is divided in two parts.
1. Administration (Server)
2. Remote Agent (Client)


We have five modules and we have implemented interfaces for each module.
These interfaces are implemented by their relative classes. And relative module uses their relative class.

So the Remote Agent (Client) registers the object for each module. 

So Administrator (Sever) can use that for remote method invocation on that machine by looking up for the object by registered name and invoke the methods that are implemented by relative class.

Same way when Remote Agent wants services from Administrator, object for that is registered by Administrator (server). And Client is looking for that object by registered name and invokes the methods.