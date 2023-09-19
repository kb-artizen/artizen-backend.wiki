### 1. maven 설치 -> pom.xml

```
<!-- spring-cloud-starter-aws -->
<dependency>
   <groupId>io.awspring.cloud</groupId>
   <artifactId>spring-cloud-starter-aws</artifactId>
   <version>2.4.4</version>
</dependency>
```

### 2. access key 입력 -> application.properties
```
# S3 Bucket
cloud.aws.credentials.accessKey=*****
cloud.aws.credentials.secretKey=*****

# AWS S3 Service bucket
cloud.aws.s3.bucket=spring-s3-artizen
cloud.aws.region.static=ap-northeast-2
cloud.aws.stack.auto=false

# multipart 
spring.http.multipart.max-file-size=1024MB
spring.http.multipart.max-request-size=1024MB
```

# 관련 영상
https://www.youtube.com/watch?v=9qABD8mf1w8