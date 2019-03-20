## iProxy

iProxy 是基于 [whistle](https://github.com/avwo/whistle) 开发的一个桌面代理工具，当前只有 macOS 版本。

## 安装

[https://iproxy-org.github.io/iproxy/download.html](https://iproxy-org.github.io/iproxy/download.html)

下载最新版本并安装

## 功能

- 代理转发功能 powered by Whistle 
- 一键开关系统代理
- 零配置，开箱即用
- 规则管理和切换
- 手机代理
- 规则匹配次数

## 配置范例
```bash
# 传统hosts配置
127.0.0.1 www.example.com # 等价于： www.example.com  127.0.0.1
127.0.0.1 a.example.com b.example.com c.example.com

# 支持带端口
127.0.0.1:8080 www.example.com # 等价于： www.example.com  127.0.0.1：8080
127.0.0.1:8080 a.example.com b.example.com c.example.com

# 支持通过域名获取host，类似DNS的cname
host://www.qq.com:8080 www.example.com # 等价于： www.example.com  host://www.qq.com:8080
host://www.qq.com:8080 a.example.com b.example.com c.example.com

# 支持通过正则表达式匹配
# // 作为正则识别
127.0.0.1:8080 /example\.com/i # 等价于： /example\.com/i  127.0.0.1：8080
127.0.0.1:8080 /example\.com/ /test\.com/

# 支持路径匹配
127.0.0.1:8080 example.com/test # 等价于： example.com/test 127.0.0.1：8080
127.0.0.1:8080 http://example.com:5555/index.html www.example.com:6666 https://www.test.com/test

# 支持精确匹配
# $表示精确匹配
127.0.0.1:8080 $example.com/test # 等价于： $example.com/test 127.0.0.1：8080
127.0.0.1:8080 $http://example.com:5555/index.html $www.example.com:6666 $https://www.test.com/test

# 转发到路径
https://www.google.com https://www.alibaba.com

# 转发到文件
www.ifeng.com file:///User/xxx/test|/User/xxx/test/index.html
# Windows的路径分隔符同时支持\和/
# 先到目录或文件/User/xxx/test，没有匹配的文件再到/User/xxx/test/index.html
www.ifeng.com file://D:/xxx/test|D:/xxx/test/index.html

# 把文件作为模板渲染
pattern tpl://filepath

# 文件的内容为 {callback}({ec: 0})，其中 {callback} 会被渲染成 callback 参数。

# 在页面内注入 js
www.ifeng.com jsAppend://filepath.js
```

## 截图

![image](https://user-images.githubusercontent.com/5436704/54577166-b14f5800-4a35-11e9-85df-942a7a629609.png)
