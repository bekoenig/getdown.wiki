Migrating from Getdown 1.8 to 2.0

## General

* groupId and package root have moved from `com.threerings.getdown` to `io.github.bekoenig.getdown`
* increased runtime to java 8

## Logging

For a better integration of getdown-core and logging customization, logging has moved to slf4j using logback.

Some log levels have new labels:
* WARNING => WARN
* SEVERE => ERROR

Additional parameters are logged without square brackets:
* Before: `2024/01/13 14:53:30.606 INFO info [key1=value1, key2=value2]`
* Now:    `2024/01/13 14:53:30.606 INFO info key1=value1 key2=value2`

The resulting failure exception is logged with the consistent pattern:  

* Before: `2024/01/20 07:15:34:092 INFO Using 'appbase' from bootstrap config [appbase=null]
Exception in thread "Getdown" java.lang.RuntimeException: m.missing_appbase
	at com.threerings.getdown.data.Application.initBase(Unknown Source)
	at com.threerings.getdown.data.Application.init(Unknown Source)
	at com.threerings.getdown.launcher.Getdown.readConfig(Unknown Source)
	at com.threerings.getdown.launcher.Getdown.detectProxy(Unknown Source)
	at com.threerings.getdown.launcher.Getdown.run(Unknown Source)
	at com.threerings.getdown.launcher.a.run(Unknown Source)
`* Now:
`2024/01/20 07:17:25.104 INFO Using 'appbase' from bootstrap config appbase=null
2024/01/20 07:17:25.105 ERROR Exception in thread "Getdown" 
java.lang.RuntimeException: m.missing_appbase
	at io.github.bekoenig.getdown.data.Application.initBase(Application.java:655)
	at io.github.bekoenig.getdown.data.Application.init(Application.java:634)
	at io.github.bekoenig.getdown.launcher.Getdown.readConfig(Getdown.java:241)
	at io.github.bekoenig.getdown.launcher.Getdown.detectProxy(Getdown.java:213)
	at io.github.bekoenig.getdown.launcher.Getdown.run(Getdown.java:205)
	at io.github.bekoenig.getdown.launcher.Getdown$1.run(Getdown.java:73)`

## Internals

* increased compiler target from java 6 to java 8 
* dropped dependency [samskivert library](https://github.com/samskivert/samskivert) and inlined necessary code
* removed custom logging facade
* replaced base64 implementation from android with `java.util.Base64`