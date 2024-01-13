Migrating from Getdown 1.8 to 2.0

## Logging

For a better integration of getdown-core and logging customization, logging has moved from java.util.logging to slf4j using logback.

Some log levels have new labels:
* WARNING => WARN
* SEVERE => ERROR

The additional logging parameters have a new format:
* Before: `2024/01/13 14:53:30.606 INFO info [key1=value1, key2=value2]`
* Now:    `2024/01/13 14:53:30.606 INFO info key1="value1" key2="value2"`