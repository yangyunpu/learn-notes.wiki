### 1，搭建 webpack 基本环境
webpack是一个模块打包机，可以分析你的项目依赖的模块以及一些浏览器不能直接运行的语言jsx、vue等转换成 js、css文件等，供浏览器使用
#### 1.1 初始化项目
在命令行中执行 npm init 然后一路回车就行了，主要是生成一些项目基本信息。最后会生成一个 package.json 文件
```
npm init
```
#### 1.2 安装webpack

```
npm i -D webpack@4.46.0 webpack-cli@3.3.11
```
### 2,包含插件和loader

```
* html:    
  html-webpack-plugin clean-webpack-plugin

* css:    
  style-loader css-loader sass-loader node-sass postcss-loader autoprefixer

* js:      
  babel-loader @babel/preset-env @babel/core @babel/polyfill core-js@2 @babel/plugin-transform-runtime
  @babel/runtime  @babel/runtime-corejs2

* vue:     
  vue-loader vue-template-compiler vue-style-loader vue vue-router axios vuex

* webpack: 

  file-loader url-loader webpack-dev-server webpack-merge copy-webpack-plugin happypack HardSourceWebpackPlugin 
  webpack-bundle-analyzer optimize-css-assets-webpack-plugin  portfinder  FriendlyErrorsPlugin

```
### ES6+ 新特性兼容
#### 1，安装依赖

```
npm i @babel/core@7.4.4 @babel/preset-env babel-loader core-js@3
```
#### 2，配置 webpack.config.js

```
{
	test: /\.js$/,
	exclude: /node_modules/,
	use: ["babel-loader"]
},
```
#### 3，配置 .babelrc（.babelrc 文件，babel-loader会读取里面的配置）

```
{
	"presets": [
		[
			"@babel/preset-env",
			{
				"useBuiltIns": "usage",
				"corejs": 3,
				"modules": false
			}
		]
	]
}
```


### 手机端安装vant
#### 1，安装依赖

```
npm install vant@next -S
```
#### 2，插件自动引入（import插件）

```
npm i  babel-plugin-import -D
```
#### 3，在***.babelrc***或***babel.config.js***的对应位置添加如下代码，重启之后即可生效。

```
// 在.babelrc 中添加配置
// 注意：webpack 1 无需设置 libraryDirectory
{
  "plugins": [
    ["import", {
      "libraryName": "vant",
      "libraryDirectory": "es",
      "style": true
    }]
  ]
}
// 对于使用 babel7 的用户，可以在 babel.config.js 中配置
module.exports = {
  plugins: [
    ['import', {
      libraryName: 'vant',
      libraryDirectory: 'es',
      style: true
    }, 'vant']
  ]
};
```


### 问题总结：
#### 1，依赖版本兼容性，所以最好要指定版本号
#### 2，热更新页面css不变，方案

```
// webpack.dev.js
module.exports = {
    ...
    optimization: {
        runtimeChunk: 'single'
    }
    ...
}
```
