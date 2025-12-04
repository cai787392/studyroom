# 多阶段构建 - 后端Dockerfile
FROM maven:3.8.6-openjdk-8 as build-stage

WORKDIR /app

# 复制pom.xml文件
COPY pom.xml .
# 复制源代码
COPY src ./src

# 构建应用
RUN mvn clean package -DskipTests

# 生产环境
FROM openjdk:8-jdk-alpine

# 安装curl用于健康检查
RUN apk add --no-cache curl

# 创建应用目录
WORKDIR /app

# 从构建阶段复制JAR文件
COPY --from=build-stage /app/target/*.jar app.jar

# 暴露端口
EXPOSE 9090

# 启动应用（添加健康检查端点）
ENTRYPOINT ["java", "-jar", "/app/app.jar", "--spring.profiles.active=docker"]