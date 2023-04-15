1. `docker-compose build`

2. Build Audiveris
```
cd audiveris && \
git config --global --add safe.directory /home/pwuser/app/audiveris && \
./gradlew build && \
tar -xf build/distributions/Audiveris-5.2.5.tar
```