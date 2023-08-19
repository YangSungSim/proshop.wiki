2023-08-19 

browserlist 관련 알림에 따라 해당 commend 실행

npx update-browserlist-db@latest --force 

proxy 통신 관련 해당 에러 메세지 발견.

Invalid options object. Dev Server has been initialized using an options object that does not match the API schema.

options.allowedHosts[0] should be a non-empty string


npm install http-proxy-middleware --save --force 설치 후 

 setupProxy.js 를 추가

const { createProxyMiddleware } = require('http-proxy-middleware');

module.exports = function(app) {
  app.use(
    '/api',
    createProxyMiddleware({
      target: 'http://localhost:8080',
      changeOrigin: true,
    })
  );
};


