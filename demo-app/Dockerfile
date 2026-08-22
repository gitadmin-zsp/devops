# 示例应用：nginx 显示版本号
# 构建时用 --build-arg VERSION=v1 注入版本号
FROM nginx:alpine
ARG VERSION=v1
RUN echo "<h1>DevOps Demo App - Version: ${VERSION}</h1>" > /usr/share/nginx/html/index.html