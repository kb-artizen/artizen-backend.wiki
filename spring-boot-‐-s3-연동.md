### 1. maven 설치 -> pom.xml

```
<!-- spring-cloud-starter-aws -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-aws</artifactId>
    <version>2.2.6.RELEASE</version>
</dependency>
		
<!-- https://mvnrepository.com/artifact/com.amazonaws/aws-java-sdk -->
<dependency>
  <groupId>com.amazonaws</groupId>
  <artifactId>aws-java-sdk</artifactId>
  <version>1.12.552</version>
</dependency>
```

### 2. access key 입력 -> application.properties
```
# S3 Bucket
cloud.aws.credentials.accessKey=
cloud.aws.credentials.secretKey=
cloud.aws.stack.auto=false
 
# AWS S3 Service bucket
cloud.aws.s3.bucket=bucket-name\uC744 \uC791\uC131\uD574\uC8FC\uC138\uC694
cloud.aws.region.static=ap-northeast-2
 
# AWS S3 Bucket URL
cloud.aws.s3.bucket.url=bucket\uC8FC\uC18C\uB97C\uC791\uC131\uD574\uC8FC\uC138\uC694
 
# multipart \uC0AC\uC774\uC988 \uC124\uC815
spring.http.multipart.max-file-size=1024MB
spring.http.multipart.max-request-size=1024MB
```


# 관련 영상
https://www.youtube.com/watch?v=9qABD8mf1w8