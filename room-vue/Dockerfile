# 前端Dockerfile
FROM node:16-alpine as build-stage

WORKDIR /app

# 复制package文件
COPY package*.json ./
RUN npm install --registry=https://registry.npmmirror.com

# 复制源代码
COPY . .

# 构建应用（确保publicPath配置正确）
RUN npm run build

# 生产环境
FROM nginx:alpine as production-stage

# 复制构建好的文件到nginx
COPY --from=build-stage /app/dist /usr/share/nginx/html

# 复制自定义nginx配置（解决路由问题）
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]