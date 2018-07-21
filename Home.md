Welcome to the happy-chat wiki!

# 技术选型
### 长连接
* WebSocket
### 协议
* Protocol Buffers
* https://github.com/google/protobuf
* https://developers.google.com/protocol-buffers/
* https://medium.com/@elye.project/simple-android-protobuf-tutorial-with-actual-code-bfb581299f47
* https://github.com/dcodeIO/ProtoBuf.js
* https://github.com/google/protobuf/tree/master/js
### 后端
spring boot: MySql,Redis,WebSocket
### Android
* Okhttp3: https://github.com/square/okhttp
* GreedDao: https://github.com/greenrobot/greenDAO
* Glide: https://github.com/bumptech/glide
* Butterknife: https://github.com/JakeWharton/butterknife
### 加密
#### android端
* 数据库密码：根据设备属性生成一个数据库密码，并通过打包编译（或者so文件）提供密钥K加密和Base64后保存在本地（sharedpreferences），对称加密（AES）
* KeyPair（PublicKey and PrivateKey）：用于登录过程中与服务端的请求获取通过PublicKey加密后的token和消息加密的密钥K ，非对称加密（RSA），并将此token和密钥K通过对称加密保存在数据库; 本地生成一个KeyPair，并同时对KeyPair加密后保存在数据库中，加密方式为对称加密
* 消息加密使用对称加密

#### 后端
* 用户密码通过hash + salt的方式保存用户的密码，不保存明文密码
* 通过用户传递过来的PublicKey加密消息密钥和token然后返回给用户