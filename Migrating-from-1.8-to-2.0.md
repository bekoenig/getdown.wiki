_Migrating from Getdown 1.8 to 2.0_

## General

* groupId and package root have moved from `com.threerings.getdown` to `io.github.bekoenig.getdown`
* increased runtime to java 8
* published standalone jar for getdown-core and -launcher with classifier `jar-with-dependencies`

## Logging

1) For a better integration of getdown-core and logging customization, logging has moved to slf4j using logback.

2) Some log levels have new identifiers:
* WARNING is now WARN
* SEVERE is now ERROR

3) Parameters in logging message are inserted using placeholders.

4) Additional parameters are logged without square brackets:
* Before: `2024/01/13 14:53:30.606 INFO info [key1=value1, key2=value2]`
* Now:    `2024/01/13 14:53:30.606 INFO info key1=value1 key2=value2`

5) The resulting failure exception is logged with timestamp and level:  
```
2024/01/20 07:17:25.105 ERROR Exception in thread "Getdown" 
java.lang.RuntimeException: m.missing_appbase
  at io.github.bekoenig.getdown.data.Application.initBase(Application.java:655)
  at ...
```

## Internals

* increased compiler target from java 6 to java 8 
* dropped dependency [samskivert library](https://github.com/samskivert/samskivert) and inlined necessary code
* removed custom logging facade
* replaced base64 implementation from android with `java.util.Base64`
* disabled obfuscation and compression with proguard