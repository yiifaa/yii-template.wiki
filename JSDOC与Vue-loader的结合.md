经过反复的测试与调整，vue-loader + webpack + jsdoc难以产生jsdoc文档，原因如下：
* 1.vue-loader不是满足jsdoc规范的文件；
* 2.webpack打包时会将vue-loader中添加的文档信息抹除；
* 3.webpack-jsdoc-plugin不支持链式操作；

其他方法：
* 1.专门为每份vue文件添加额外的jsdoc文件