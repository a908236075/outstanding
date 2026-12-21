# 模块化

CommonJS对于node serve端服务的标准,ES6语法更倾向于前端的语法.

## CommonJS

###  导出

1. exports 
2. module.exports  直接导出对象更好

最终导出以module.exports 为准

![image-20261221112553029](picture/CommonJS与ES6模块化/image-20261221112553029.png)

## ES6语法

### 解构和重命名

![image-20261221151317764](picture/CommonJS与ES6模块化/image-20261221151317764.png)

### 导出

![image-20261221152440987](picture/CommonJS与ES6模块化/image-20261221152440987.png)

![image-20261221152840864](picture/CommonJS与ES6模块化/image-20261221152840864.png)

使用了默认的导出 export default 导入的时候可以随便命名来接这个导出.

## 解决问题

全局污染,依赖混乱问题,

其实就是模块的导入和导出  模块化之后的好处.