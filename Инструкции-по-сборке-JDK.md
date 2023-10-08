## Devkit
Скачать и распаковать devkit (ссылка в ТГ)

## Boot/Build JDK 
Скачать и распаковать openjdk под x86_64, который будет использоваться в качестве bootjdk и buildjdk для кросс-компиляции

https://builds.shipilev.net/openjdk-jdk/

https://builds.shipilev.net/openjdk-jdk/openjdk-jdk-linux-x86_64-server-release-gcc12-glibc2.36.tar.xz

## Сборка JDK

Скачать исходники из этого репозитория

В папке с исходниками openjdk (указав пути к devkit, BootJDK, BuildJDK):
```sh
sh ./configure --with-debug-level=release --openjdk-target=riscv64-unknown-linux-gnu --with-devkit=PATH_TO_UNPACKED/DEVKIT --with-boot-jdk=PATH_TO/BOOT_JDK --with-build-jdk=PATH_TO/BUILD_JDK --enable-cds=yes --with-native-debug-symbols=zipped --disable-warnings-as-errors
```

`make images`

собранная jdk будет лежать в папке `build/.../images/jdk/`