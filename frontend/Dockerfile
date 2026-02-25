#Builder stage - 빌드파일들을 생성하고 생성된 파일과 폴더들은 /user/src/app/build 로 들어감
FROM node:16-alpine as builder
WORKDIR /app
COPY ./package.json ./
RUN npm install
COPY . .
RUN npm run build

#Run stage - nginx 베이스이미지를 가져와서 builder 에서부터 생성된 파일들을 copy해줌
FROM nginx
EXPOSE 3000 
COPY ./nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build  /usr/share/nginx/html
