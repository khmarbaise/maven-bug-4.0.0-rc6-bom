# Maven 4 BOM Example

Reference for this repository is a bug issue:

https://github.com/apache/maven/issues/12640

```shell
mvn -Dmaven.repo.local=$(pwd)/.m2  clean install -Drevision=1.0.0-1
```