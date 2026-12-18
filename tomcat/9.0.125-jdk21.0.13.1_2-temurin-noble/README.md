# Tomcat 9.0.125 / Temurin Java 21 / Ubuntu Noble

This context builds `webratio/tomcat:9.0.125-jdk21.0.13.1_2-temurin-noble` from the official `tomcat:9.0.125-jdk21-temurin-noble@sha256:00edf0fa40020c79a6f49171e56efb5111933f44e73c6690c4c1fdfee4d49c05` OCI image index. It uses the Temurin Java 21.0.13.1+2 runtime supplied by that pinned base image.

The certificate blocklist update adds the 16 impacted certificate SHA-256 fingerprints in `emudhra-blocked-sha256.txt` to the JDK certificate blocklist. The fingerprints come from the [eMudhra impacted-intermediates snapshot](https://emudhra.we-have-a-problem.com/impacted-intermediates.json), captured 2026-10-22.

The image runs as UID/GID `1001:1001`. At startup it copies the JDK truststore to `/usr/local/tomcat/temp/cacerts` and imports any `*.cer` files mounted read-only at `/opt/certs`. For a read-only root filesystem, provide writable mounts for `/usr/local/tomcat/logs`, `/usr/local/tomcat/temp`, `/usr/local/tomcat/work`, `/usr/local/tomcat/upload`, `/usr/local/tomcat/webapps`, and `/home/tomcat`.

`/javadump.sh` writes to Tomcat's writable `temp` directory by default. Pass an explicit mounted path as its first argument for persistent dumps. The connector limits request parameters to `10000` by default.

The image uses the YourKit 2026.9.167 container agent for each supported architecture and verifies its SHA-256 during the build.

### Build

```sh
docker buildx build --platform linux/amd64,linux/arm64 --tag webratio/tomcat:9.0.125-jdk21.0.13.1_2-temurin-noble --push .
```
