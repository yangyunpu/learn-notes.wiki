### 1，uniapp页面通过webview引入h5

```
<template>
    <view>
    	<web-view :src="url" :webview-styles="webviewStyles" @message="getH5Message"></web-view>
    </view>
</template>

data() {
	return {
		webviewStyles: {
			progress: {
				color: '#FF4632'
			}
		},
		url: this.$C.accessPath,
		// url: '/hybrid/html/index.html'
	}
},
```
### 2，获取页面webview对象：

```
onReady() {
	// #ifdef APP-PLUS
		var currentWebview = this.$scope.$getAppWebview() //此对象相当于html5plus里的plus.webview.currentWebview()。在uni-app里vue页面直接使用plus.webview.currentWebview()无效
		setTimeout(() => {
			this.wv = currentWebview.children()[0]
		}, 1000); //如果是页面初始化调用时，需要延时一下
	// #endif

},
```
### 3，h5页面引入uni-app的SDK

```
<script type="text/javascript" src="./uni.webview.1.5.2.js"></script>
```
### 4，uni交互方法 @message="getH5Message"


```
methods: {
    getH5Message(e) {
        // h5交互方法
        let that = this
		let item = e.detail.data[0]
		switch(item.type) {
			console.log(item.value)
			// #ifdef APP-PLUS
			case 'scan':
				uni.scanCode({
					success: function (res) {
						console.log('条码类型：' + res.scanType);
						console.log('条码内容：' + res.result);
						getApp().globalData.webView.evalJS(`window.myScan(${JSON.stringify(res)})`)
					}
				});
				// #endif
				break;
		}
    }
```
### 5，h5交互方法
h5向uni传递数据:

```
uni.postMessage({
    data: {
      value: JSON.stringify(obj),
      type: 'scan',
    }
})
```

h5获取uni传值：

```
// 扫码方法uni
window.myScan = (msg) => {
  console.log("首页扫码内容",msg)
}
```
### 6，版本更新

##### 结合uniCloud云开发
1，在云数据库中创建一个 user 表

![image](https://exp-picture.cdn.bcebos.com/edafb3bcbe2f4770eba92f6c6f3b3b8603217908.jpg?x-bce-process=image%2Fresize%2Cm_lfit%2Cw_500%2Climit_1%2Fformat%2Cf_auto%2Fquality%2Cq_80)

2，编写云函数并且操作云数据库,在 Hbuilder X中cloudfunctions目录右键“新增云函数”，新增的 testAdd 云函数添加代码，再右键“上传部署”


```
'use strict';

const db = uniCloud.database();

// 获取 `user` 集合的引用

const user = db.collection('user');

exports.main = async (event, context) => {

//返回数据给客户端

let res = await user.add({name: '张三'});

return res;

};
```
##### 3，页面调用云函数

```
let res = await uniCloud.callFunction({

    name: 'testAdd',
    
    data: {name: '张三'}

})
```
4，版本更新函数
==event为客户端上传的参数==
```
'use strict';
exports.main = async (event, context) => {
  //event为客户端上传的参数
  console.log('event : ' + event)

  let result = {
    isUpdate: false
  }

  let appid = event.appid
  let clientVersion = event.version

  //这是通过HTTP接口访问的
  if (event.headers) {
    appid = event.queryStringParameters.appid
    clientVersion = event.queryStringParameters.version
  }

  //根据UA判断系统平台
  const os = /iPhone|iPad/.test(context.CLIENTUA) ? 'ios' : 'android'

  if (appid && clientVersion) {
    const db = uniCloud.database();

    const collection = db.collection('uni-app-version')
    const record = await collection.where({
      appid: appid
    }).limit(1).get()

    if (record && record.data && record.data.length > 0) {
      let versionInDb = record.data[0][os]
      if (compare(versionInDb.version, clientVersion) == 1) {
        result.isUpdate = true
        result.note = versionInDb.note
        result.url = versionInDb.url
		result.version = versionInDb.version
      } else {
        result.msg = '当前版本已经是最新的，不需要更新！'
      }
    } else {
      result.msg = 'AppId不匹配'
    }
  }

  console.log('检查结果：', result);

  //返回数据给客户端（必须要await 、return）
  return result
};
```
5，uniCloud云常用语法（必须要await 、return）
`const db = uniCloud.database();`  // 获取数据库对象
`const collection = db.collection('uni-app-version')` // 获取名为 uni-app-version 的集合

```
const record = await collection.where({
  appid: appid
}).limit(1).get() // get具体数据, limit(1)限制条数
```

```
// 单条插入（增加）
let res = await user_table.add({
  name: 'Ben',
  type: {
      className: '一年级'
  }
})
return {
    code: 200,
    msg: '添加成功',
    data: res2
}
```

`record.remove()` // 删除

collection对象的方法可以增和查数据，删和改不能直接操作，需要collection对象通过doc()或 get() 得到指定的记录后再调用 remove() 或 update() 方法进行删改。
count、where、skip、orderBy、limit、field 方法要 get() 结合使用，只有当调用 get() 时，才会真正的发送查询请求，其他方法则是为了查询更精准的数据而去设置查询条件


    
