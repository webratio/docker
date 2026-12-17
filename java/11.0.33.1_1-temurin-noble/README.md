# Java 11.0.33.1+1 / Temurin Noble

This context builds `webratio/java:11.0.33.1_1-temurin-noble` from `eclipse-temurin:11.0.33.1_1-jdk-noble@sha256:ebe97c6c2805238fdb608973723bcd33ffd2d2cb2d3fbb8e26a8c71f422f4c5a` (base reference checked 2026-12-17).

The 16 impacted certificate SHA-256 fingerprints in `emudhra-blocked-sha256.txt`, from the eMudhra snapshot dated 2026-10-22, are appended to the JDK's `blocked.certs`. The JKS default workaround remains enabled in `$JAVA_HOME/conf/security/java.security`.

### Build

```sh
docker buildx build --platform linux/amd64,linux/arm64 --tag webratio/java:11.0.33.1_1-temurin-noble --push .
```