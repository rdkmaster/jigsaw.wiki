## 制作Angular App版本流程
 - 安装nodejs v6.x
 - 配置npm镜像，[详情](https://github.com/rdkmaster/jigsaw/blob/master/docs/how-to-use-npm-mirror-inside-of-zte/index.md
)
 - 在app目录下执行`npm install`，下载包依赖
 - 运行 `sh node_modules/.bin/ng build -aot -prod --base-href='/rdk/app/xxx/'`，`base-href`为公共的url，如果想要生产版本可以debugger，加上`-sm`
 - dist下的文件即为最终的产品，要拷贝到服务里，文件路径要和配的`base-href`一致，浏览器访问地址是 host:port/rdk/app/xxx/
 - 访问rest服务，需要在RDK的nginx.conf里加proxy_pass，类似这样
```
location /mars_home/ {
    proxy_pass http://localhost:xxx/mars_home; // xxx是端口
}
```
 - 路由配合nginx服务（解决刷新页面的问题）
路由加hash
```
    RouterModule.forRoot(routerConfig,
         {
             useHash: true
         }),
```
在RDK的nginx.conf里加proxy_pass，类似这样
```
location = /mars_home/web {
    proxy_pass http://localhost:xxx/mars_home/web/index.html; // xxx是端口
}
```
