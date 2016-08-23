# Before you go live..
#### Ensure the following:
* Check to see that your application is not using any test placement or application IDs
  * Any use of a test ID will trigger a warning log message
  * If you need to create a proper Yieldmo Application and/or Placement ID, please contact your Yieldmo Account Manager, or [Yieldmo Support](support@yieldmo.com)
* Disabled Yieldmo's SDK Logging:
```java
YMLogger.setLogLevel(LogLevel.None);
```
