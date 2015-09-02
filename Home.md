## Lessons Learned
### IllegalArgumentException in ClassReader
This was resolved when I upgraded the ASM version to 5.0.2, as described [here](https://issues.apache.org/jira/browse/TWILL-82).  I am using Java 1.8 and ASM 4.0 does not understand Java 1.8.

