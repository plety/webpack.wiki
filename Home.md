Welcome to the webpack wiki!
https://github.com/webpack-china/awesome-webpack-cn/

1	Webpack 功用
webpack通过调用外部的脚本或工具可以对各种各样的格式的文件进行处理：
如分析JSON文件并把它转换为JavaScript文件；
如把下一代的JS文件（ES6，ES7)转换为现代浏览器可以识别的JS文件；
如对React的开发，合适的Loaders可以把React的JSX文件转换为JS文件；
如处理css中的url；
如处理图片，转码为base64；
如合并js文件，减少请求数，等等……
2	安装webpack
2.1	Npm安装
1.	npm install webpack –g		 //全局安装 可以使用webpack命令 
2.	npm install webpack –save	 //本地安装 打包需要引入本地webpack文件
2.2	使用
命令：webpack
2.2.1	寻找当前目录下的 webpack.config.js 
2.2.2	搜索webpack入口文件
module.exports = {
    entry: './index.js'
}

2.2.3	找到输出路径，输出打包文件
module.exports = {
    //入口文件
    entry: './index.js',
//输出路径
output: {
        path: './dist',
        publicPath: '/dist/',
        filename: 'build.js'
    }
}

3	配置webpack
3.1	打包js文件
3.1.1	使用babel将es6转化为es5 
npm install babel-cli –S

3.2	打包样式
3.3	打包图片
图片的转码（base64）
3.4	打包字体
url-loader
3.5	增加热更新（自动打包）
webpack-dev-server 提供了一个服务器和实时重载（live reloading） 功能。当我们在文件中做些更改并且保存。可以在控制台中看到正在编译。完成之后，页面会自动刷新
如何使用webpack-dev-server
1、安装webpack-dev-server
[javascript] view plain copy
npm install webpack-dev-server -g //全局安装  
npm install webpack-dev-server --save-dev //安装到当前项目

4	如何用npm run
4.1	配置package.json



2、涉及到的知识
1.	入口：设置入口文件；
2.	出口：设置打包后的文件夹以及文件命名；
3.	babel-loader：用于将es6、es7等语法，转换为es5语法；
4.	css-loader：用于处理css文件（主要是处理图片的url）；
5.	style-loader：将转换后的css文件以 style 标签形式插入 html 中；
6.	postcss-loader：一般用于添加兼容性属性前缀；
7.	less-loader：以 less 语法来写 css ；
8.	url-loader：用于将图片小于一定大小的文件，转为 base64 字符串；
9.	file-loader：url-loader 不能转换 base64字符串 的文件，被这个处理（主要用于设置打包后图片路径，以及CDN等）；
10.	html-withimg-loader：用于加载html模板；
11.	html-webpack-plugin ：用于将已有 html 文件作为模板，生成打包后的 html 文件；
12.	clean-webpack-plugin：用于每次打包前清理dist文件夹
13.	CommonsChunkPlugin：提取 chunks 之间共享的通用模块
