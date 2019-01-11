## install
```
$ git clone https://github.com/solarconnect/core_devbox
$ cd devbox
$ git clone https://github.com/solarconnect/core_web
$ git clone https://github.com/solarconnect/core_api
$ brew install gradle // build tool gradle 필요
$ ./dc_all_build.sh
```

## rebuild
```
$ cd devbox
$ ./docker-build-api.sh # api 변경시
$ ./docker-build-web.sh # web 변경시 (npm 변경 기타 등등)
```