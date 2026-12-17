# Java 8u514-b01 / Temurin Noble

This context builds `webratio/java:8u514-b01-temurin-noble` from `eclipse-temurin:8u514-b01-jdk-noble@sha256:91e7c8037c34c18acf7767e27bb936c803be3f42920a3627bcfb3e4c2782a6dc` (base reference checked 2026-12-17).

The 16 impacted certificate SHA-256 fingerprints in `emudhra-blocked-sha256.txt`, from the eMudhra snapshot dated 2026-10-22, are appended to the JDK's `blacklisted.certs`.

### Build

```sh
docker buildx build --platform linux/amd64,linux/arm64 --tag webratio/java:8u514-b01-temurin-noble --push .
```