## Maven添加本地jar包到本地私库方法：
````shell
mvn install:install-file -Dfile="D:\authentication-1.5.0.jar"  -DgroupId="com.hollysys.smartfactory" -DartifactId="authentication" -Dversion="1.5.0" -Dpackaging="jar"
````
##### 需要添加双引号！！！