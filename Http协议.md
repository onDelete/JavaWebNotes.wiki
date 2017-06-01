## 状态码
* 200：请求成功并完成整个处理过程。
* 400-499：客户端请求有错误。
* 500-599：服务器端有错误。
## Http响应头
* Location: 服务器通过这个头，来告诉浏览器跳到哪里
* Server：服务器通过这个头，告诉浏览器服务器的型号
* Content-Encoding：服务器通过这个头，告诉浏览器，数据的压缩格式
* Content-Length: 服务器通过这个头，告诉浏览器回送数据的长度
* Content-Language: 服务器通过这个头，告诉浏览器语言环境
* Content-Type：服务器通过这个头，告诉浏览器回送数据的类型
* Refresh：服务器通过这个头，告诉浏览器定时刷新
* Content-Disposition: 服务器通过这个头，告诉浏览器以下载方式打数据
* Transfer-Encoding：服务器通过这个头，告诉浏览器数据是以分块方式回送的
* Expires: -1  控制浏览器不要缓存
* Cache-Control: no-cache  
* Pragma: no-cache