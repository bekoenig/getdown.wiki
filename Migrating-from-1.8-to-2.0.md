_Migrating from Getdown 1.8 to 2.0_

## General

* groupId and package changed from `com.threerings.getdown` to `io.github.bekoenig.getdown`
* minimum runtime is java 8
* standalone jar for getdown-core and -launcher have classifier `jar-with-dependencies`
* disabled obfuscation and compression with proguard for better troubleshooting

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

6) Process outputs are passed directly to logging

7) On enabled debugging mode (debug=true), standard outputs from process are logged at debug level 