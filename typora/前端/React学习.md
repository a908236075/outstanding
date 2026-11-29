# 学习笔记

## 组件

### 定义

1. ![image-20250727100517111](picture/React学习/image-20250727100517111.png)

## useState

1. ![image-20250727101033228](picture/React学习/image-20250727101033228.png)
2. 规则:状态是不可变的,改变它不会引发视图的更新,替换才能更新.
3. ![image-20250720114414305](picture/React学习/image-20250720114414305.png)

## React中获取DOM

1. ![image-20250727101718904](picture/React学习/image-20250727101718904.png)

## 组件通信

1. ~~~react
   import logo from './logo.svg';
   import './App.css';
   import {useState} from "react";
   import {lodash} from "lodash/seq";
   import {type} from "@testing-library/user-event/dist/type";
   import {useRef} from "react";
   
   function  Son(props){
       console.log(props);
       return <div> this is son,{props.name}</div>
   
   }
   function App() {
       const name ='this is app name';
       return (
           <div>
              <Son name={name}
              age={18}
              isTrue={true}
              child={<span>我是span</span>}
              ></Son>
           </div>
       )
   }
   
   export default App;
   
   ~~~


## Redux

1. ![image-20250803140630858](picture/React学习/image-20250803140630858.png)
1. ![image-20250731000013987](picture/React学习/image-20250731000013987.png)

### 创建步骤

1. 使用React toolkit 创建counterStore
2. 到index.js中将属性组合起来
3. ![image-20250803141356381](picture/React学习/image-20250803141356381.png)
4. ![image-20250803141526740](picture/React学习/image-20250803141526740.png)
5. ![image-20250803141653472](picture/React学习/image-20250803141653472.png)

### 提交action传递参数

1. ![image-20250803142109926](picture/React学习/image-20250803142109926.png)

### 异步状态操作

![image-20250803142245306](picture/React学习/image-20250803142245306.png)

