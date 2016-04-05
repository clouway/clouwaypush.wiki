Welcome to the clouwaypush wiki!

Server-side setting.

1)  
  Add clouwaypush-2.0.jar to the project classpath.  
  
  *If you use IntellijIdea:  
  -create lib folder /if such do not exists/  
  -paste the jar file in it  
  -right click on it and choose `add as library`  

2)  
  In the Guice module add the next lines:  
```java
    int subscriptionsRenewTimeInMinutes = 10;
    install(new PushChannelModule(subscriptionsRenewTimeInMinutes, GsonPushEventSerializer.class));
```  


### Documentation
* [Subscribe for event](Subscribe-for-event)

