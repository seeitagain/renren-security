#使用官方 openjdk 镜像
FROM openjdk:8-jdk-alpine

# 安装字体 生成验证码时使用
RUN apk add --no-cache fontconfig ttf-dejavu

#暴露端口
EXPOSE 8080

#设置工作目录
VOLUME /tmp

#复制构建好的jar文件到容器中
COPY target/*.jar app.jar

#启动命令
ENTRYPOINT ["java","-jar","app.jar"]