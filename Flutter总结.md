>Java环境要装

>关于虚拟机，电脑要BIOS设置允许虚拟设备
[参考](https://blog.csdn.net/sihai12345/article/details/72868635)

>Flutter要设置环境变量，才能全局使用 bin ，用户环境变量里配置：PUB_HOSTED_URL     https://pub.flutter-io.cn

export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
>项目中要用淘宝镜像之类的，否则项目报错（现在不用配置这些了）


```
        maven { url 'https://maven.aliyun.com/repository/google' }
        maven { url 'https://maven.aliyun.com/repository/apache-snapshots'}
        maven { url 'https://maven.aliyun.com/repository/central'}
```

>接下来是在vscode上运行项目
##### 1，先打开虚拟机
##### 2，打开终端cd项目根目录，flutter run 等候运行
##### 3,如何在vscode上面直接运行，不需要Android Studio上的虚拟机？p8

flutter upgrade 更新flutter sdk
---
>项目运行的技巧

1，热更新 “r”  
2，网格显示 “p”  
3，安卓和IOS切换 “o”   
4，关闭虚拟机 “q”    
5，vscode中调试即debug实现热更新  
6，vscode直接打开虚拟机，在右下角点击No Device 此时弹出命令  
如有虚拟机打开，下面是安装新的虚拟机（create new creates and launches a new android emulator）   
7，升级flutter：flutter upgrade  
8，Awesome Flutter snippets  中vscode生成代码片段  


9，调接口时的坑：  [详情](https://www.jianshu.com/p/59fc5ed37453)
*  main.dart页面引用如下  
```
import 'package:http/http.dart' as http;
```
*  则pubspec.yaml文件要引用
```
http: '>=0.11.3+12'
```
*  不然报如下的错：

```
Your application could not be compiled, because its dependencies could not be established.
The following Dart file:
  D:\flutter\Demo\flutter-get-data-master\lib\main.dart
...refers, in an import, to the following library:
  package:http/http.dart
That library is in a package that is not known. Maybe you forgot to mention it in your pubspec.yamlfile?
```

