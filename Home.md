[TOC]

# 1、前端发展史

- 纯粹页面展示 `（html/css）` `web1.0` 刚出现
- 2.0 网页需求 越来越复杂，要求动画效果 交互 `jquery`、插件
- 互联网+ 前端需 4g普及（手机硬件提升） 混合开发 多端（安卓、ios、小程序、h5、pc端cs软件）

# 2、vue 是什么？

是一套**用于构建用户界面**的**渐进式框架**。与其它大型框架不同的是，Vue 被设计为可以**自底向上逐层应用**。Vue 的核心库只关注视图层，不仅易于上手，还便于与第三方库或既有项目整合。另一方面，当与现代化的工具链以及各种支持类库结合使用时，Vue 也完全能够为复杂的单页应用提供驱动。

# 3、vue特点

- mvvm
  - 双向数据绑定 `m v vm` 无需关注 `dom` 操作（无需关注视图），只需要关注数据即可
- 组件化
  - 组件 页面上的 公共小单元（如 网页头部 商品卡片）
-  对比`jquery` 和 `vue`（`react`）区别
  - `jquery js库`  命令式开发 -- 告诉 计算机 每一步的步骤，让计算机去执行
  - `vue js框架`     声明式开发 -- 告诉计算机我要的结果，中间怎么执行，由vue(react)自己执行
- 一切是**数据为核心**，使用数据来驱动视图刷新（不要想着去操作dom）

# 4、vue实例初体验

```js
// 引入vue
script src="vue.js"

// 实例化一个vue对象
let vm = new Vue({
    // 选项
    el:"#box",   // vue控制区域
    data:{       // 用于存放vue的状态
        msg:123
    },
    methods: {   // 用于存放vue的方法
        fn () {} 
    }
})
```

# 5、外部挂载vue实例

```js
 let vm = new Vue({
     data:{
        msg:123
     }
 })
 vm.$mount(document.querySelector("#box"));
```

# 6、模板的语法

- 插值

  - 文本

  ```js
  #{{ msg }}
  // msg为vue实例data中的状态
  #{{ 值/加减乘除/三目运算符/短路(&&,||) }}
  // 例
  {{ msg }}                         // 这是msg信息  // msg为vue实例data中的状态 msg:"这是msg信息"
  {{ "里面是js规范" }}                // 里面是js规范
  {{ 1+2 }}                         // 3
  {{ 2>1?"这是真的":"这是假的" }}      // 这是真的
  {{ 2<1 || 3 }}                    // 3
  ```

**【注】**

- 模板中 是js环境（要求放表达式或者值）（不会放语句）
- 模板中的变量 和 函数 必须是 实例上的属性或者方法
- if结构不能用 ifelse也不能用

- 模板中 js全局变量只能使用vue白名单上的内容

```shell
'Infinity,undefined,NaN,isFinite,isNaN,' +
'parseFloat,parseInt,decodeURI,decodeURIComponent,encodeURI,encodeURIComponent,' +
'Math,Number,Date,Array,Object,Boolean,String,RegExp,Map,Set,JSON,Intl,' +
'require'     
```

# 7、vue指令

vue 扩展了 标签属性的功能，赋予它一些特殊的功能

- 语法

```js
v-指令名字
```

- 使用方法 -- 同标签的属性
- 指令

```js
#v-model      将表单的值 与 data中的状态 进行 双向绑定
<input type='text' v-model='inputText'>
// inputTxt是vue实例中data中的状态
// input的value与inputText进行双向绑定,一方改变，另一个同步进行变化

#v-text       将元素的内容 与data状态进行双向绑定
<div v-text='msg'><div>
// msg是vue实例中data中的状态
// msg即div中的文本内容,二者双向绑定，一方改变，另一个同步进行变化
// 一般不使用v-text,而是直接使用模板{{  }}

#v-html       将内容解析成 html （慎重使用，一般后台返回富文本内容时使用）
// 出于安全考虑{{  }}和v-text都不会渲染富文本
<p>Using v-html directive: <span v-html="rawHtml"></span></p>
// 其中rawHtml="<span style='color:red;'>RED</span>"是vue实例data的一个状态
#浏览器解析为:
<p>Using v-html directive: 
	<span v-html="rawHtml">
        <span style='color:red;'>RED</span>
    </span>
</p>

#v-bind属性    将一个普通的任意标签的属性（可以是自定义属性）的值，与vue一个数据进行绑定
#简写          :属性='属性值'
<div v-bind:class='classtype'></div>
// 简写为
<div :class='classtype'></div>

#v-on:        将vue方法绑定到标签上
#简写          @事件='事件函数'
// 方法一
#使用场景: 一般场景
<button @click="fn">按钮</button>
new Vue({
    methods:{
        fn(e){
            // 这种绑定方式 fn就是事件函数，第一个参数就是事件对象
        }
    }
})

// 方法二
#使用场景: 需要传入参数
<button @click="fn($event)">按钮</button>
 new Vue({
     methods:{
         fn(e){
             // 这种绑定方式 fn是普通调用，不再是事件函数，需要得到事件对象需要手动传入 $event
         }
     }
 })
```

**【总结】<元素 v-指令="xxx"> 指令的值需要写在引号中：**

- 也是js环境
- 里面可以写表达式 不能写语句 
- 全局函数 只能使用白名单中 相当于模板中的语法

# 8、事件、按键、鼠标修饰符

```js
// 事件 修饰符是由点开头的指令后缀来表示的。赋予了事件一些特殊的功能
#.stop       阻止事件冒泡
#.prevent    阻止默认事件
#.capture    在捕获阶段触发
#.self       只能通过元素本身触发，后代元素无法触发，子元素不会触发父元素绑定的事件
#.once       只触发一次
#.passive    滚动事件，提升性能

冒泡是从内到外（.stop）  捕获是从外到内(.capture)
vue中原生事件 
@click="clickHandle(num,$event)" //num是需要的参数，$event是原生的事件对象

@click="add1(), add2()"  //一次点击事件触发多个函数，用逗号隔开，函数调用时加（）

//按键修饰符   @keydown
#.enter       	键盘事件按回车时触发事件
#.tab    		键盘事件按tab时触发事件
#.delete    	键盘事件按delete时触发事件
#.esc      
#.up       
#.down       
#.right       
#.left       

//鼠标修饰符   @click
#.left       
#.right       
#.middle 

//精确修饰符   @click
#.exact   @click.ctrl.exact    按住ctrl并点击click绑定的div时才会触发的事件
```

# 9、条件渲染

```js
// 一切以数据为核心 不要去操作dom
#v-if
#v-else-if
#v-else

#v-show

/*
相同点：都是控制元素的显示、消失 值true显示 false消失
不同点：值为false时， v-show是改变元素的display属性none v-if直接移除元素
    如果初始值为false 则 v-if绑定的元素 压根初始不加载（惰性）
使用场景：
  1，v-show适用于 频繁切换状态的场景
  2，v-if适用于 初始不加载 切不频繁切换的状态
*/
```

# 10、列表循环

```html
#arr
<li v-for="item in arr">
	{{item}}
</li>

// 拿下标
<li v-for="(item,index) in arr">
	{{item}}
</li>

#json
<li v-for="value in json">
	{{value}}
</li>
// json拿key
<li v-for="(value,key) in json">
	{{value}}
</li>
// json拿key和index
<li v-for="(value,key,index) in json">
	{{value}}
</li>
//注意：*********
//循环的每一项加 独一无二的key值,后期获取数据从数据库中获取，一般使用id作为key
<li v-for="(item,index) in arr" :key="index">
	{{item}}
</li>


attention!!!!!!
v-if v-for 同时做渲染时，v-for的优先级高于v-if 
建议 	外层的循环使用template 避免页面上渲染多层div
let list={
    first:'lee',
	second:'teach',
	third:'rose'
    }
<template  v-for='(value,key,index) in list' :key="index">
    <div v-if="key !== 'second'">
        {{value}}
    </div>
</template>
```

# 11、vue中的class style

```shell
#动态的属性

#:class *****
#:class = v-bind:class
div :class="a"  -->解析  div class='box'
div :class="[a,b]" -->解析 div class="box box2"
div :class="{box3:c}"  --> div class="box3"
div :class="{box3:d}"  --> div class="" 
new Vue({
    data:{
        a:"box",
        b:"box2",
        c:true,
        d:false
    }
})

#:style ***
#:style = v-bind:style
div :style="a"  -->解析 div style='width:"100px";height:"100px";background:"red;'
div :style="{width:wh}"  -->解析 div style='width:"100px";'
new Vue({
    data:{
        a:{
            width:"100px",
            height:"100px",
            background:"red
        },
        wh:"100px"
    }
})
```

# 12、 表单

- 修饰v-model

```shell
#.lazy    v-model 会变成change 事件驱动 即失去焦点时才会同步
#.trim    自动去除开头结尾空格
#.number  将输入的值自动转换成number类型，过程同parseFloat 注意如果这个值无法被 parseFloat() 解析，则会返回原始的值。
```

- 表单的双向绑定

```js
//input  textarea 
message="data"
<input v-model="message"/>
<textarea v-model="message"/>
//checkbox 多选   v-model绑定的message是个空数组
 message=[]
<input type="checkbox" v-model="message" value="jack"/>jack
<input type="checkbox" v-model="message" value="rose"/>rose
<input type="checkbox" v-model="message" value="lisa"/>lisa
此时需要写v-model 也需要写value属性 选中哪个value message这个数组中会包含哪个被选中的value值
//radio 单选   v-model绑定的message是个空字符串
 message=''
<input type="radio" v-model="message" value="jack"/>jack
<input type="radio" v-model="message" value="rose"/>rose
<input type="radio" v-model="message" value="lisa"/>lisa
此时需要写v-model 也需要写value属性 选中哪个value message这个字符串会是哪个被选中的value值
//select 下拉列表
//单选   message=""//空字符串
<select v-model="message">
    <option value="" disabled>请选择内容</option>
    <option value="A">A</option>
    <option value="B">B</option>
    <option value="C">C</option>
    <option value="D">D</option>
</select>
//多选 multiple属性  message=[]//空数组  
<select v-model="message" multiple>
    <option value="" disabled>请选择内容</option>
    <option value="A">A</option>
    <option value="B">B</option>
    <option value="C">C</option>
    <option value="D">D</option>
</select>
option很多时，在data里面直接定义options options=[{text:'A',value:'A'}]，
<option v-for="item in options" :value="item.value">{{item.text}}</option>
```

# 13、对象拷贝

- 浅拷贝

【定义】只拷贝对象的基础属性值，对属性值为对象或数组的属性则拷贝指针。

即，如果对象属性为数组或对象，改变其中元素，则新旧对象同步发生改变

```js
#扩展运算符...进行拷贝
var newobj = {
    ...obj
}
#Object.assign({}, obj)对象合并进行拷贝
var newobj = Object.assign({}, obj);
```

- 深拷贝

【定义】拷贝对象的所有属性作为一个全新的对象。拷贝前后的对象互不影响。

```js
#递归算法拷贝

#JSON.parse(JSON.stringify(obj))克隆
var newobj = JSON.parse(JSON.stringify(obj))
```



# 14、ref获取dom

`vue` 不推荐操作`dom` 如果要操作 `dom` ：

- 原生js方法
- ref

```html
<div id="box">
	<button @click="fn">按钮</button>
	<div class="box" ref="box">div</div>
	<p ref="op">p标签</p>
</div>

<script>
new Vue({
	el:"#box",
	data:{
	},
    methods:{
        fn(){
            // console.log(document.querySelector(".box"));
            console.log(this.$refs);
            /*
            this.$refs 
            {
                box:div,
                op:p
            }
            */
            console.log(this.$refs['box']);
            console.log(this.$refs.box);
            console.log(this.$refs.op);
        }
    }
})
</script>
```

#  15、侦听器

- 侦听器：检测一个数据(状态)的变化，只要变化了，就会触发某个函数
- watch属性

```js
new Vue({
    el:"#box",
    data:{
        msg:123,
        json:{
            a:10,
            b:1
        }
    },
    watch:{
        // 监听基本数据类型
        msg(newVal,oldVal){ // 只要msg发生改变就会触发这个函数
            // newVal: 改变后的值
            // oldVal: 改变前的值
        },
        // 监听对象的某一个键发生改变
        "json.a"(newVal,oldVal){ //一定加上字符串 
            // newVal: 改变后的值
            // oldVal: 改变前的值
        },
        // 监听整个对象是否发生改变
        json:{  
            handler(newVal,oldVal){
				// newVal: 改变后的值
            	// oldVal: 改变前的值
            },
            deep:true  //深度监听
        }
    }
})
```

# 16、计算属性

模板内的表达式非常便利，但是设计它们的初衷是用于简单运算的。在模板中放入太多的逻辑会让模板过重且难以维护，所以，对于任何复杂逻辑，你都应当使用**计算属性**。

- 需要一个状态 依赖另一个状态，（另一个状态变化，当前状态也要同步变化，此时需要使用计算属性）

```js
<div id='box'>{{ msg2 }}</div>  // dlrow olleh

new Vue({
    el: '#box',
    data:{
    	msg:'hello world',
        num: 1
    },
    computed:{
        msg2(){
        	return this.msg.split("").reverse().join("")
        }
    }
})
```

**【注】**

> computed 里写法是方法，编译后是实例一个属性，同data中的属性同级，所以不能和实例上已有属性同名（如data中的数据和methods中的方法)
>
> 计算属性是基于它们的响应式依赖进行缓存的，当依赖不变时，调用多次，计算属性只会初始计算一次，剩下几次都使用第一个计算 缓存的结果（依赖改变会重新计算）
>
> * 计算属性是它依赖的数据变化时才会重新执行计算，但methods中的方法则是只要页面重新渲染就会执行计算

- 直接修改计算属性
  - 不建议直接修改 计算属性，还应该修改依赖（从数据源头触发）
  - 计算属性有两个拦截器： `getter 获取值`  、`setter 设置值`

```js
num2: {
    //  上面的写法 相当于 只写了get
    get(){
        // return 什么 num2就是什么 num如果不变 num2 的get不会重新计算
        return this.num/2;
    }, 
	set (val) {
        // 当直接修改 num2 会调用set函数(注意，获取到的num2不会变，num2永远基于get中的return依赖，只有依赖变了才会重新计算get重新获取新值)
        // 修改依赖
        this.num = val*2;
	}
}
# 总结：最好不要直接修改计算属性的值，如果要修改，修改 计算属性的依赖的值
```

# 17、MVVM原理

**深入了解响应式**

- 双向绑定的基本原理

```js
Object.defineProperty(对象,属性,{
  get(){},
  set(){}
})
```

**【注】**

> 这个方法在IE8及以下版本 不支持 （即vue不兼容IE8及以下浏览器）
>
> 用于拦截 对象的 设置 或 获取的操作
>
> 获取就会调用 get
> 设置就会调用 set

- vue双向绑定的基本原理

```
当你把一个普通的 JavaScript 对象传入 Vue 实例作为 data 选项，Vue 将遍历此data对象所有的 属性，并使用 Object.defineProperty 把这些 属性 劫持，并全部转为 getter/setter。

每个组件实例都对应一个 监听者(watcher实例)，每一个getter和setter被调用时，会触发监听者 监听的事件,监听回调函数就会触发，在这个回调函数中 触发了render函数 ，render触发会 重新生成 虚拟dom和数据未修改前的在内存中存储的上一次的虚拟dom树进行比较（diff算法），得到最优的一种方案来更新真实dom，再将更新后的dom结构用虚拟dom保存，更新内存中存储虚拟dom
```

![mvvm原理](https://cn.vuejs.org/images/data.png)



# 18、MVVM补充

- 基本数据类型

  - 问题描述

  ```js
  # 如果一个数据，在初始化 data中没有定义，而是，后续操作动态添加，vue监听不到这个数据的变化,会造成 数据 改变视图不刷新
  
  new Vue({
      data: {
          a: 10
      },
      methods: {
          fn(){
              this.b = 10;
          }
      }
  })
  // 由于初始化时b不存在，所以没有被 Object.defineProperty 捕获，后添加的b只有getter，没有setter
  ```

  - 解决方案

  ```js
  #一、初始化前，在data中定义该属性
  
  #二、使用set添加该属性
  this.$set(target,index/key,value)
  ```

- 复杂数据类型 --- 对象

  - 问题描述

  ```js
  # 如果一个对象中的某个键，在初始化 data中没有定义，而是，后续操作动态添加，vue监听不到这个键的变化,会造成 数据 改变视图不刷新
  
  new Vue({
      data: {
          a: {
              aa: 1,
              bb: 2
          }
      },
      methods: {
          fn(){
              this.a.cc = 3;
          }
      }
  })
  // 由于初始化时cc不存在，所以没有被 Object.defineProperty 捕获，后添加的cc只有getter，没有setter
  ```

  - 解决方案

  ```js
  #一、初始化前，在data中定义该属性
  
  #二、使用set添加该属性
  this.$set(Object,key,value)
  
  this.$set(a,'cc',3)
  ```

- 复杂数据类型 --- 数组

  - 问题描述

  ```shell
  # Object.defineProperty()无法捕获到数组 某些操作
  # 数组[index] = 值
  # arr.length = xxx  // 不要直接改变length 改用splice()
  ```

  - 解决方案

  ```js
  #一、使用set添加该属性
  this.$set(Arry,index,value)
  
  #二、使用数组方法进行修改
  splice
  ```

# 19、虚拟dom

- 虚拟dom

```js
#是用js对象的结构来描述dom树

<div id="box" class="a">
    <p class="op">我是p</p>
    <span>我是span</span>
    我是内容
</div>

{
    tag:"div",
        attrs:{
            id:'box',
            className:'a'
        },
        children:[
            {
                tag:'p',
                attrs:{
                    className:"op"
                },
                children:[
                    '我是p'
                ]
            },
            {
                tag:'span',
                attrs:{},
                children:['我是span']
            },
            '我是内容'
        ]
}
```

- 为什么要用虚拟dom?虚拟dom在vue mvvm中参与了什么过程？

```shell
// 数据更新 => dom更新
// 每一次都会在内存中存储一份虚拟dom，当前真实dom对应虚拟dom（包括第一次加载）

直接操作dom是很耗性能的，所以我们在数据改变后，不会直接修改真实dom树，而是先调用render函数，生成 最新的 虚拟dom结构，和数据未修改前的在内存中存储的上一次的虚拟dom树进行比较（diff算法），得到最优的一种方案来更新真实dom，再将更新后的dom结构用虚拟dom保存，更新内存中存储虚拟dom
```

- diff算法

```shell
diff 让dom树，逐层进行比较（一层对一层（1---1   2---2））

如果每一层 虚拟dom还有独一无二key值，按照，这一层的相同key进行比较（相当于电影院中座位号（几排几号）），所以在做循环 v-for 时，一定要给循环每一项加 独一无二key（提高diff算法比较效率，更快渲染真实dom）
```

[虚拟dom相关文献资料](https://www.jianshu.com/p/af0b398602bc)

# 20、nextTick

- 问题描述

```shell
数据更新后，视图刷新前---中间过程 : 生成虚拟dom-》diff比较新旧虚拟dom-》更新真实dom
这会造成一个问题，改变数据后，立即获取最新的dom，是获取不到，获取是改变前的dom
```

- 解决方案

```shell
vue设置了一个观察者 ：Vue.nextTick()
```

```js
# Vue.nextTick( [callback, context] )
Vue.nextTick( () => {
    // 这个回到会在 真实dom更新完毕后触发
    // 在此处获取dom元素，获取的是最新dom上的元素
})
```

# 21、解决模板中闪烁的问题

- 问题描述

```shell
代码自上而下运行，加载模板时还未能解析里面的内容，只有当Vue实例加载后，才会重新解析里面的内容，会造成刚打开页面显示{{ 变量 }}，一会后 显示内容
```

- 解决方案

```shell
# 给 模板的元素 加上 v-cloak属性
# 原理：
  当vue编译后，会自动 去除 模板中元素的 v-cloak属性

# CSS
[v-cloak]{
	display:none;
}
# HTML
<div v-cloak>
	{{ msg }}
</div>
```

# 22、组件

-  定义一个组件

```js
# 组件也是Vue实例（不是显式new Vue）,所以 实例有的属性和方法组件都有
组件是页面的一部分，具有复用性，且复用时data是当前所使用的组件独享，不会影响其他页面该组件的使用

# 定义一个组件
const CommonHead = {
    template, // 指定当前组件的 视图
    data:,
    methods,
    watch,
    computed
}
```

- 组件挂载（组件在没有挂载前只是一个普通的对象 new Vue）

  - 全局挂载

  ```js
  # （挂载到 Vue） 在任意一个地方（el:"#app"）控制范围都可以使用
  Vue.component("组件名",组件对象) // 注意：组件名建议使用大驼峰（也可以使用连接符-）
  
  ***js**
  // 定义一个 头部组件
  const CommonHead = {
    template: `
      <div>
        <h1>我是公共的头部组件</h1>  
        <h2>我是副标题</h2>
      </div>
    `
  }
  // 挂载到全局上
  Vue.component('CommonHead', CommonHead)
  const vm = new Vue({
    el: '#app'
  })
  **html**
  <div id="app">
    <common-head></common-head> // 会被替换为template里的内容
  </div>
  ```

  - 局部挂载 

  ```js
  # 在其他组件或实例中挂载，此时只能在挂载组件的模板中使用这个组件
  
  **js**
  // 定义logo组件
  const Logo = {
    template: `
      <h3> 我是logo组件 </h3>
    `
  }
  // 定义一个 头部组件
  const CommonHead = {
    template: `
      <div>
        <h1>我是公共的头部组件</h1>
        <logo></logo> // logo组件挂载在头部组件上，在头部组件内使用logo组件
      </div>
    `,
    components: { // 包含 Vue 实例可用组件的哈希表
      Logo // 讲Logo局部挂载到头部组件上
    }
  }
  // 头部组件挂载到全局上
  Vue.component('CommonHead', CommonHead)
  const vm = new Vue({
    el: '#app'
  })
  
  **html**
  <div id="app">
  	<common-head></common-head>
  </div>
  ```

- 使用组件

```shell
<组件名></组件名> 或
<组件名 />
```

【注】

> 组件中的data 必须是 一个函数 返回一个对象
>
> 每个组件有自己的作用域，组件内部的数据，和方法只能在组件内部使用（如想跨组件，需要组件间通信）
>
> 定义组件名建议使用大驼峰，或者使用连接符'-'
>
> 使用时 改为 下划线 (如组件名"CommonHead",使用时：<common-head></common-head>)
>
> 局部组件 在哪个组件的components中注册，就只能在这个组件的template中使用
>
> 组件的template 有且只能有一个根标签（元素）



# 23、组件补充

- 组件的data属性

```js
# 组件的data属性必须是一个函数 返回一个对象
data () {
    return { // 形成了闭包，形成了自己单独作用域
        属性: 属性值
    }
}
// 原因: 组件会在 其他组件中多次挂载和使用，如果 data是一个对象，引用类型 值传递的是地址，会造成多个父组件中操作子组件的数据时 互相影响
```

- 组件的template属性

```js
# 组件 template属性中必须 有且只有一个根组件（如果使用v-if v-else-if v-else也可以同时写多个保证只显示一个）

// ERROR:
template: `
    <div>
        <h1>我是公共的头部组件</h1>  
        <h2>我是副标题</h2>
    </div>
    <button @click="change">改变数据</button>`
// SUCCESS:
template: `
    <div>
        <h1>我是公共的头部组件</h1>  
        <h2>我是副标题</h2>
    	<button @click="change">改变数据</button>`
    </div>
```

- template外部挂载

  - script标签挂载

  ```js
  <script id="tpl" type="text/html"> // [text/html]可加可不加，不加会出现红色波浪线，但不影响编译
      <div>
      	<h1>我是公共的头部组件</h1>  
      	<h2>我是副标题</h2>
      	<button @click="change">改变数据</button>
      </div>
  </script>
  <script>
      const CommonHead = {
          template:"#tpl",
          data () {
              return {}
          },
          methods: {},
          ...
      }
  </script>
  ```

  - template标签挂载

  ```js
  <template id="tpl">
      <div>
      	<h1>我是公共的头部组件</h1>  
      	<h2>我是副标题</h2>
      	<button @click="change">改变数据</button>
      </div>
  </template>
  <script>
      const CommonHead = {
          template:"#tpl",
          data () {
              return {}
          },
          methods: {},
          ...
      }
  </script>
  ```


# 24、组件间的关系和通信

单向数据流：子组件可以使用父组件传过来的值，但不能修改该值（因为如果子组件可以修改的话，在其他子组件使用该值的地方也会改变，会引起错误和混乱），建议子组件自定义一个变量，使这个变量的值等于父组件传过来的值，去单独改变自定义的变量的值

由于组件嵌套使用 组件间的关系可以分为以下几种： 父子、兄弟...**

**容器组件：** 一般是 **路由组件** --- 当前 路由对应的页面（组件） 

**UI组件：** 一个页面中可以抽离很多独立公共的部分（UI组件，如网页的头部，轮播） ，值负责**展示数据**和收集数据，不做业务逻辑的处理

- **父向子通信**

  - **props通信**   使用props通信，若拿不到值，检查 注意大小写、驼峰

  ```js
  # 子组件中新增props属性，属性值是数组，数组中存放待接收参数列表（定义参数名字）
  // 子组件
  let  CommonHead={
      template:`
      <div>    
      	<h1>我是 {{title}} 的标题</h1>
      	<h2>我是 {{ subTitle }} </h2>  
      </div>
      `,
      props:['title',"subTitle"] // 接受来自父组件的数据"title"、"subTitle",可以在CommonHead组件中使用
  }
  
  # 在父组件中，使用子组件的自定义标签，通过属性的形式传入父组件的数据
  // 父组件
  let Home = {
      template:`
      <div>
      	<h4>我是home组件</h4>
      	<common-head :title="myTitle" :subTitle=" '我是home组件副标题' "></common-head>
  		// 属性名和子组件props属性中接收列表中的变量名必须相同
  		// 属性传参可以是静态的: title="这是静态数据"
  		// 也可以是动态的: :title="myTitle"(myTitle是父组件data中的状态) 【:title是v-bind:title的简写】
      </div>
      `,
      data(){
          return {
              myTitle:"首页组件"
          }
      },
      components: {
          CommonHead
      }
  }
  ```

  - **props验证**

  > props通信，没有校验props数据类型，以及必须填写情况、默认值等情况，导致代码不健壮

  **验证类型**

  - 数据类型(type)

  > String        字符串
  > Number    数字
  > Boolean    布尔类型
  > Array        数组类型
  > Object      对象
  > Date          日期
  > Function   函数
  > Symbol     占位符

  - 是否必须填写(required)

  > required:true/false  默认值是false

  - 默认值(default)

  ```js
  props: {
      propa:String,  // 只验证type(类型)可以直接写类型预定义的值
      propb:[String,Number]  // type是多个类型中的一个 使用[]
      propc:{  // 类型为'String',且必须填写，不能为空
      	type:String,  
      	required:true
      },
      propd:{  // 类型为'String'，且默认值为'xxx'
      	type:String,
      	default:'xxx'
      }，
      propE:{  // 类型为'String'，且默认值为'xxx'
      	type:String,
      	default:()=>{
              return "XXX"
          }
      }
  }
  
  # 【注】此时props的值不在是数组，而是对象
  ```

  - 【说明1111】

    > ```
    > props中定义的参数名会自动 编译成 实例（组件）属性（同data中的属性以及计算属性中的属性）
    > props里属性名不能和data中以及methods和计算属性等里的内容重名
    > 数据类型为引用数据类型(Array/Object)时,默认值必须是一个函数的返回值,形成闭包，生成自己单独的作用域【default: ()=>Array/Object】
    > props不建议在子组件中直接改变值（单向数据流）【易于维护】
    > 
    > 1、父组件传值是，如果值很多 可以使用v-bind="params"
    > 父组件
    > params:{
    >     count1:1234,
    >     count2:3456,
    >     count3:4567,
    >     count4:7890,
    > }
    > <parent>
    >  <children v-bind="params"/>
    > </parent>
    > 子组件  接收
    > props:{
    >     count1:{
    >     type:Number,
    >     required:true
    >     },
    >     count2:{
    >     type:Number,
    >     required:true
    >     },
    >     count3:{
    >     type:Number,
    >     required:true
    >     },
    >     count4:{
    >     type:Number,
    >     required:true
    > }
    > 2、属性传的时候使用 count-abc   子组件接受时需要使用 countAbc
    > 父组件
    > <parent>
    >  <children :count-abc="count"/>
    > </parent>
    > 子组件 接收时使用驼峰
    > props:["countAbc"]
    > ```

    

  - 【说明22222】

  > ```js
  > // Non-prop属性  一般做样式修饰时起作用
  > 1、父组件传值，子组件未用props接收时，vue底层会直接将父组件传的值，作为子组件的根节点的属性
  > 
  > 2、如果不想将值作为子组件根节点的属性存在，则需要给子组件添加属性inheritAttrs:false
  > 
  > 3、子组件未使用props接收
  >     可使用 v-bind="$attrs" 将父组件传的"所有值"作为属性绑在子组件上
  >     也可使用 :msg="$attr.msg" 将父组件传的"某个值"作为属性绑在子组件上
  >     使用 直接使用this.$attrs.XXX
  > ```

  

- **子向父通信**

  - **事件进行通信** 事件弹射传递参数

  ```js
  # 通过 事件弹射 形式通信
  
  // 子组件
  let son = {
      template: `
  	<div>
  		子组件
  		<button @click='biu'>点击<button>
  	</div>
  	`,
      data () {
          return {
              msg: '这是子组件的值!'
          }
      },
      methods: {
          biu () {
              # this.$emit('自定义事件名',携带参数)
              this.$emit('piu',this.msg) // 弹射一个自定义事件，并携带参数
              // 当click事件触发执行biu函数，子组件会弹射触发事件piu，并执行相应的事件处理函数fn
              // click触发-》执行biu()-》弹射piu-》执行fn
          }
      }
  }
  
  // 父组件  函数调用时不需要<son @piu='fn(msg)'><son>
  //        只需要在方法中fn(msg){}就能拿到子组件的传来的参数
  let father = {
      template: `
  	<div>
  		子组件
  		<son @piu='fn'><son>
  	</div>
  	`,
      methods: {
          fn (msg) {
              alert(msg) // 参数即为子组件传来的数据
          }
      },
      components: {
          son
      }
  }
  ```

- 子组件和父组件之间存在双向绑定关系  (少见)

```js
1,双向绑定单个数据  
//父组件
<children v-model='count'>
//子组件 必须使用modelValue接收父组件传的值
 props:['modelValue']  必须使用modelValue接收
 <button @click="handleClick"></button>

handleClick(){
    this.$emit("update:modelValue" , this.modelValue+2)
 }
2,双向绑定单个数据
//父组件
<children v-model:count1='count1' v-model:count2="count2">
//子组件
 props:['count1','count2']  必须使用modelValue接收
 <button @click="handleClick1">count1+</button>
 <button @click="handleClick2">count2+</button>
handleClick1(){
    this.$emit("update:count1" , this.count1+2)
 }
handleClick2(){
    this.$emit("update:count2" , this.count2+2)
 }
```



- 兄弟组件通信** 

  - **中央事件总线**

  ```js
  # 原理：利用一个第三方的 实例 进行弹射事件和监听事件
  # 弹射事件: 第三方实例.$emit("自定义事件名",携带的参数)
  # 监听事件: 第三方实例.$on("自定义事件名",回调函数)
  
  let eventBus = new Vue();
  eventBus.$emit("自定义事件名",携带的参数)
  eventBus.$on("自定义事件名",回调函数)
  
  # 实例
  let eventBus = new Vue(); // 第三方实例 -- 负责弹射和监听事件
  // 子组件1
  let CommonTitle1 = {
      template:`
      <div>
      	子组件1
      	<button @click="biubiubiu">点击传数据</button>
      </div>
      `,
      data(){
          return {
              msg:"我是子组件1的数据"
          }
      },
      methods:{
          biubiubiu(){
              eventBus.$emit("piu",this.msg)
              // 通过第三方实例弹射事件
          }
      }
  }
  // 子组件2
  let CommonTitle2 = {
      template:`
      <div>
      	子组件2
      	{{msg}}
      </div>
      `,
      mounted(){
          // 通过第三方实例监听事件
          eventBus.$on("piu",(msg)=>{
              this.msg = msg;
          })
      },
      data(){
          return {
              msg:"我是子组件2的数据"
          }
      }
  }
  // 父组件
  let Home = {
      template:`
      <div>
      	home页内容  
      	<common-title1></common-title1>  
      	<hr/>
      	<common-title2></common-title2>  
      </div>
      `,
      components:{
          CommonTitle1,
          CommonTitle2
      }
  }
  ```

# 25、通信方式补充(不常用)

- **ref属性进行通信**

**通常是父组件获取子组件上的状态**

将ref属性绑定在组件上

```js
<father-component>
	<child-component ref="child"></child-component>
</father-component>

# 在父组件中
this.$refs['child'] / this.$refs.child  // 可以获取到child这个组件
```

**【注】**

> ```
> 不推荐使用，因为子组件通常是复用的，通过ref获取到子组件后进行修改，会导致所有子组件发生改变
> ```

- **`$parent` 和 `$children`**

```js
# 在子组件中 this.$parent 可以直接得到父组件

# 在父组件中 this.$children[下标] 直接得到子组件
```

**【注】**

> ```
> 不推荐使用
> 	因为子组件通常是复用的，通过$children获取到子组件后进行修改，会导致所有子组件发生改变
> 	父组件里面通常使用多个子组件，子组件通过$parent获取到父组件后进行修改，可能会造成一些错误
> ```

- **provide/inject通信**

```js
# 在父组件中新添provide选项，负责存放向子组件传递的数据
let Home={
    provide:{
        demo:值
    }
}

# 在子组件中新添inject属性，负责接收父组件向子组件传递的数据                                     可多层传递 父组件到子组件到孙子组件，只要父组件中provide了某个数据，在其所有的后代组件中，需要使用，只需要使用inject接收即可
let Child={
	inject:['demo'] // 数组内的值，存放的是接收数据的键
}
```

# 26、插槽

- **插槽初体验**

**插槽 -- 占位符：实现组件在不同父组件中使用，内部可以有不一样 代码块（html）**

```js
# 1、定义组件时，在子组件的template属性中加入<slot></slot>占位
# 2、使用组件时，在组件的自定义标签内添加html代码，该代码会自动灌入到slot的位置

// 子组件 child
{
    template: `
    <div>
    	<h2>我是子组件</h2>
    	// 下面结构在不同的组件中使用是不一样的
    	<slot></slot>
    </div>`
}

// 在父组件中
{
    template:`
    <div>
    	<child>
    		<h5>我是插槽对应的内容</h5>  // 子组件child里的<slot></slot>会被替换为<child></child>里的内容
    	</child>
    </div>`,
}
```

- **具名插槽(命名插槽)**

  **当一个子组件内，需要多个插槽时，需要给插槽进行命名，使用组件时，组件中的内容，可以有针对的灌入不同的命名的插槽中**

  ```js
  # 1、子组件中，给slot添加name属性 <slot name='child'></slot>
  # 2、父组件使用时，给代码片段添加slot属性，属性值为对应的name
  
  // 子组件 child
  {
      template:`
      <div>
          <h2>我是子组件</h2>
          <slot name="xm"></slot>
          <slot name="xq"></slot>
      </div>`
  }
  
  // 父组件
  {
      template:`
      <div>
          <h2>我是父组件</h2> 
          <child>
              <div slot="xq">  // slot属性的值，对应插槽 name
                  <button>我是小强</button>
              </div>
              <div slot="xm">  // slot属性的值，对应插槽 name
                  <h3>我是小明</h3>
  			</div>
          </child>
      </div>`
  }
  或者
  {
      template:`
      <div>
          <h2>我是父组件</h2> 
          <child>
              <div v-slot:xq>  // slot属性的值，对应插槽 name
                  <button>我是小强</button>
              </div>
              <div v-slot:xm>  // slot属性的值，对应插槽 name
                  <h3>我是小明</h3>
  			</div>
          </child>
      </div>`
  }
  ```

- **作用域插槽**

  ```js
  //父组件
  <children v-slot="slotProps">
      <div>{{slotProps.item}}</div>
  </children>
  //父组件使用时 解构写法
  <children v-slot="{item}">
      <div>{{item}}</div>
  </children>
  
  //子组件  通过item属性将要显示的值传给父组件
  list=[1,2,3]
  <template>
    <div class=''>
        <slot v-for="item in list" :item="item"/>
    </div>
  </template>
  ```

  



【注】

> ```
> 在使用组件时，内容中如果没有加slot属性对应命名插槽，会默认灌入到没有名字的slot中
> ```

# 27、transition组件--过渡动画

**transition组件用于控制组件、元素的显示消失切换效果**

- **使用步骤**

  - 1.使用**\<transition>**组件包裹需要切换的 组件 / 元素

  ```html
  <transition name="animation">
      <div v-show="isShow" class='box'>
          切换显示的元素 / 组件 
      </div>
      <button>按钮</button>
  </transition>
  ```

  - 2.定义**过渡类名**

  > ```
  > 【初始状态】 v-enter
  > 【过渡状态】 v-enter-active
  > 【结束状态】 v-leave-to
  > 【过渡状态】 v-leave-active
  > ```

  ![过渡类名](https://cn.vuejs.org/images/transition.png)

  ```css
  /*初始状态*/
  .animation-enter{
      opacity:0;
    	transtion:translateX(-400px) rotate(360deg);
      /* 初始状态：
      透明度为0
      div左移400px
      旋转360°
      */
  }
  /*显示过渡*/
  .animation-enter-active{
  	transtion:all 1s;
      /*1s后从初始状态，过渡到显示状态*/
  }
  /*
  初始状态->div正常显示 耗时1s
  即{opacity:0;transtion:translateX(-400px) rotate(360deg);}->{opacity:1;transtion:translateX(0) rotate(0);} 耗时1s
  */
  
  /*结束状态*/
  .animation-leave-to{
  	opacity:0;
    	transtion:translateY(400px) scale(0.1);
      /* 结束状态：
      透明度为0
      div右移400px
      缩小10倍
      */
  }
  /*消失过渡*/
  .animation-leave-active{
  	transtion:all 1s;
      /*1s后从显示状态，过渡到结束状态*/
  }
  /*
  div正常显示->结束状态 耗时1s
  即{opacity:1;transtion:translateY(0) scale(1);}->{opacity:0;transtion:translateY(400px) scale(0.1);} 耗时1s
  */
  ```

  **【注】**

  > ```
  > 1、transition只能控制单个 组件/元素 的动画（无法控制多个）
  > 2、使用v-if、v-else-if、v-else可以控制多个平行 组件/元素 （多个元素同时只显示一个，本质上还是控制单个元素）
  > 【如果v-if控制的是相同标签的元素，那么每个元素必须添加key，不然diff算法更新dom最优方法:更新class等属性，而不是增删元素】
  > 3、<transition>添加mode属性: 控制v-if、v-else-if、v-else控制的多个元素动画（多个元素同时只显示一个，本质上还是控制单个元素）
  >     属性值: 
  >     	out-in // 新元素先进行过渡，完成之后当前元素过渡离开
  >     	in-out // 当前元素先过渡离开，完成之后新元素过渡进入
  > ```

  - 3.添加切换事件

  ```html
  <transition name="animation">
      <div v-show="isShow" class='box'>
          切换显示的元素 / 组件
      </div>
      <button @click="isShow=!isShow">{{ isShow?"隐藏":"显示" }}</button> 
      // 点击进行显示切换
  </transition>
  ```

- **CSS过渡**

即给上面例子中的 **.animation-enter-active**、**.animation-leave-active** 这些类名应用的CSS样式

- **使用transition组件结合CSS动画**

  **即使用transition组件结合animation属性**

  - 1.使用**\<transition>**组件包裹需要切换的 组件 / 元素

  ```html
  <transition name="ani">
      <div v-show="isShow" class='box'>
          切换显示的元素 / 组件 
      </div>
      <button>按钮</button>
  </transition>
  ```

  - 2.定义动画

  ```css
  @keyframes 动画名 {
      /*关键帧*/
      0% {
          transform: scale(0);
      }
      50% {
          transform: scale(1.5);
      }
      100% {
          transform: scale(1);
      }
  }
  /*【补充】
  animation-fill-mode属性规定动画在播放之前或之后，其动画效果是否可见.
  属性值: none、forwards、backwards、both
  */
  ```

  - 3.定义**过渡类名**

  ```css
  /*【注】transition组件结合animation属性只需要定义v-enter-active和v-leave-active即可*/
  .ani-enter-active {
      animation: 动画名 周期时间 延迟时间 动画运动的类型 运动次数 顺序;
  }
  
  .ani-leave-active {
      animation: 动画名 .5s;
  }
  ```

  - 4.添加切换事件

  ```html
  <transition name="animation">
      <div v-show="isShow" class='box'>
          切换显示的元素 / 组件 
      </div>
      <button @click="isShow=!isShow">{{ isShow?"隐藏":"显示" }}</button> 
      // 点击进行显示切换
  </transition>
  ```

  - **【结合animatecss库】**

  ```css
  /*1.引入animate.css*/
  /*2.使用animatecss库中的运动状态*/
  .ani-enter-active{
      animation:1s 运动状态(即库里的类名，不用加".");
  }
  .ani-leave-active{
      animation:1s 运动状态;
  }
  ```

- **transition-group组件 做列表动画**

  **用于控制多个元素的动画**

  - 直接使用**\<transition-group>**标签控制多个 元素/组件

  ```html
  <ul>
      <transition-group name="xxx">
          <li v-for="(data,index) in datalist" :key="data">{{ data }}</li> 
      </transition-group>
  </ul>
  ```
  
  - **\<transition-group>**标签会自动实例化为一个**\<span>**标签
  
  ```html
  <!--上述例子会实例化为：-->
  <ul>
      <span>
          <li>XXX</li>
          <li>XXX</li>
          ...
      </span>
  </ul>
  ```
  
  显然在ul里用span包裹li不是我们想要的结果，为了解决这个问题，**\<transition-group>**提供了一个`tag`属性
  
  ```html
  <transition-group tag="ul" name="xxx">
  	<li v-for="(data,index) in datalist" :key="index">{{ data }}</li> 
  </transition-group>
  
  <!--上述例子会实例化为：-->
  <ul>
      <li>XXX</li>
      <li>XXX</li>
      ...
  </ul>
  ```
  
  **【注】**
  
  > ```
  > <transition-group>包裹的元素必须设置key值
  > key值最好选取id，或者值不一样的data，否则执行添加和删除操作时，通过diff算法，操作的元素会出错
  > ```
  
  
  

# 28、mixin 混入

**当多个组件有相同属性、方法、监听器、计算属性....，可以定义一个公共混入（注入到任意一个组件）**

- 定义一个**mixin**混入

```js
let mixin1 = {
    // data要有自己的作用域（复用）
    data(){
        return {}
    },
    methods:{},
    watch:{},
    components:{},
    computed:{}
    ....
}
```

**【注】mixin混入的结构一定要和组件的结构保持一致**

- 注入**mixin**混入

在需要 注入的组件中设置 **mixins**属性

```js
let Home={
    template:``,
    data(){
        return {}
    },
    methods:{},
    mixins:[mixin1] // 数组--可注入多个混入
}
```

**【注】**

> ```
> mixin属性不建议和组件中的属性同名
> mixin混入中的属性和组件中属性重名的情况下，系统默认使用组件的属性值
> 组件中data的优先级高于mixin中data的优先级
> ```

# 29、vue自定义指令

> ```shell
> 指令：扩展了 html标签属性功能
> 使用方法：v-指令名="值"
> ```

- **全局 指令(hooks)**

```js
Vue.directive('指令名',{
    // 钩子函数
    bind(){},
    inserted(){},
    update(){},
    componentUpdated(){},
    unbind(){}
})

# eg:
Vue.directive('指令名字',{
    bind(el,binding){
        //el 是绑定元素(dom对象)
        //binding是一个对象,binding对象的name属性是指令名字,value属性使用指令传的参数
        // 只调用一次，指令第一次绑定到元素时调用。在这里可以进行一次性的初始化设置【只在虚拟dom[json对象]中生成，还未创建dom，不可进行dom操作】
    },
    inserted(el,binding){
        //el 是绑定元素(dom对象)
        //binding是一个对象,binding对象的name属性是指令名字,value属性使用指令传的参数
        // 被绑定元素插入父节点时调用 (仅保证父节点存在，但不一定已被插入文档中)【已经创建了dom节点，但还未被插入文档，已经可以进行一些dom操作】
    }
})
```

- **局部 指令(hooks)**

> ```
> 局部指令: 使用场景--只能在注册的组件中使用
> ```

```js
let 组件名 = {
    directives:{
        指令名字: {
            // 钩子函数
            bind(){},
            inserted(){},
            update(){},
            componentUpdated(){},
            unbind(){}
    	}
    }
}
```

- 使用自定义指令

```js
# js
Vue.directive('mycolor',{
    inserted(el,binding){
        // 绑定 v-mycolor="x颜色"的元素/组件，背景色为x颜色
        // 该函数只调用一次，后续修改属性值，颜色不会发生改变
        // 需要在update里重新执行 el.style.backgroundColor = binding.value;
        el.style.backgroundColor = binding.value;
    },
})

# html
<div id='box'>
    <div v-mycolor="'red'">1234</div> # 自定义指令里为js环境 
</div>
```

**【注】钩子函数**

- **钩子函数**
  - `bind`：只调用一次，指令第一次绑定到元素时调用。在这里可以进行一次性的初始化设置。【只在虚拟dom[json对象]中生成，还未创建dom，不可进行dom操作】
  - `inserted`：只调用一次，被绑定元素插入父节点时调用 (仅保证父节点存在，但不一定已被插入文档中)。【已经创建了dom节点，但还未被插入文档，已经可以进行一些dom操作】
  - `update`：所在组件的 VNode 更新时调用，**但是可能发生在其子 VNode 更新之前**。指令的值可能发生了改变，也可能没有。但是你可以通过比较更新前后的值来忽略不必要的模板更新 (详细的钩子函数参数见下)。
  - `componentUpdated`：指令所在组件的 VNode **及其子 VNode** 全部更新后调用。
  - `unbind`：只调用一次，指令与元素解绑时调用。
- 钩子函数的参数 (即 `el`、`binding`、`vnode` 和 `oldVnode`)
  - `el`：指令所绑定的元素，可以用来直接操作 DOM。
  - `binding`：一个对象，包含以下 property：
    - `name`：指令名，不包括 `v-` 前缀。
    - `value`：指令的绑定值，例如：`v-my-directive="1 + 1"` 中，绑定值为 `2`。
    - `oldValue`：指令绑定的前一个值，仅在 `update` 和 `componentUpdated` 钩子中可用。无论值是否改变都可用。
    - `expression`：字符串形式的指令表达式。例如 `v-my-directive="1 + 1"` 中，表达式为 `"1 + 1"`。
    - `arg`：传给指令的参数，可选。例如 `v-my-directive:foo` 中，参数为 `"foo"`。
    - `modifiers`：一个包含修饰符的对象。例如：`v-my-directive.foo.bar` 中，修饰符对象为 `{ foo: true, bar: true }`。
  - `vnode`：Vue 编译生成的虚拟节点。
  - `oldVnode`：上一个虚拟节点，仅在 `update` 和 `componentUpdated` 钩子中可用。



# 30、过滤器

用于模板中，对模板渲染的数据做一层过滤（对于数据做一些简单的修改再输出）

> ```
> 语法：{{ a | currency }} 
> ```

- **全局过滤器**

```js
Vue.filter("过滤器名字",(v,data)=>{
    // data为过滤器传入的形参
	return xxx
})
```

- **局部过滤器**

```js
let 组件名={
    filters:{
        "过滤器名字":(v,data)=>{
    		// data为过滤器传入的形参
            return xxx
        }
    }
}
```

- **使用**

```shell
不传参
    {{ 状态 | 过滤器名字 }}
    <div :attr="状态 | 过滤器名字">
传参
    {{ 状态 | 过滤器名字(参数) }}
    <div :attr="状态 | 过滤器名字(参数)">
    
【过滤的串联】
	{{ 状态 | 过滤器1名字 | 过滤器2名字 }}
```

 

# 31、组件生命周期

> ```
> 生命周期: Vue实例从创建-运行-销毁的过程
> Vue实例有一个完整的生命周期，也就是从开始创建、初始化数据、编译模板、挂载Dom、渲染→更新→渲染、销毁等一系列过程
> ```

- **生命周期**

> ```shell
> # 四大阶段
> 初始化【beforeCreate、created】
> 编译(视图 渲染、挂载)【beforeMount、mounted】
> 更新(更新数据、视图刷新)【beforeUpdate、updated】
> 销毁、卸载【beforeDestroy、destroyed】
> ```

![组件生命周期](https://cn.vuejs.org/images/lifecycle.png)

- **生命周期钩子**

> ```
> vue提供了不同时期的生命周期的钩子函数，来监控不同的生命周期过程，在这些钩子函数中，可以做不同的操作
> 初始化【beforeCreate、created】
> 编译(视图 渲染、挂载)【beforeMount、mounted】
> 更新(更新数据、视图刷新)【beforeUpdate、updated】
> 销毁、卸载【beforeDestroy、destroyed】
> ```

```js
# beforeCreate 在实例初始化之后，数据观测 (data observer) 和 event/watcher 事件配置之前被调用，此时无法调用data和methods方法等。
# created 实例已经初始化，以及对data数据的监听，在这里可以使用data和methods方法【使用场景:调用组件初始化数据请求函数，即调用获取数据的ajax函数】
# beforeMount dom挂载之前，此时还无法操作dom
# mounted dom挂载完毕，在这里获取获取渲染后dom【可以做一些特效(绑定一些全局的事件...)】
# beforeUpdate 数据更新，视图重新渲染之前
# updated 数据更新，视图渲染之后，在这里可以获取更新后的dom
# beforeDestroy  实例销毁之前,在这里可以清除定时器，销毁全局事件【如:滚动】
# destroyed 实例销毁之后

// 【补充】
# activated  组件激活
# deactivated 组件停止使用
# errorCaptured  捕获错误钩子
//【注】
/*activated
deactivated
当一个组件 通过 keep-alive组件缓存 之后，所有的生命周期都不会重新调用，原因组件被缓存了没有真正的销毁。
activated 组件再一次使用时，会调用 让缓存的组件 局部刷新（调用局部刷新 数据的 请求函数）
deactivated 组件 停止使用时会调用 （清除定时器 销毁全局的事件）*/
```

# 32、动态组件和keep-alive

**动态组件\<component>**

vue提供了一个组件**\<component>**用来动态加载组件

- 使用`is`属性切换组件

```html
<div id="app">
    <component :is="page"></component>
    <footer>
        <ul>
            <li><a @click='page="home"'>home</a></li>
            <li><a @click='page="list"'>list</a></li>
            <li><a @click='page="mine"'>mine</a></li>
        </ul>
    </footer>
</div>
/*
component组件会根据is属性的属性值，加载对应的组件
点击a标签修改父组件的page值，进而重新加载组件
*/
```

```js
const vm = new Vue({
    el: "#app",
    components: {
        home: {
            template: `<div>home</div>`
        },
        list: {
            template: `<div>list</div>`
        },
        mine: {
            template: `<div>mine</div>`
        }
    },
    data: {
        page: 'home'
    }
})
```

**\<keep-alive>**

当从app列表页进入详情页后，再次返回列表页时，列表页还处在之前加载的位置(列表页没有重新加载)

使用vue的**\<keep-alive>**组件可以实现该功能【包裹其他组件，缓存其他组件】

- 使用**\<keep-alive>**包裹需要缓存的组件

```html
<div id="app">
    <button @click='isShow = !isShow'>按钮</button>
    <keep-alive>
        <child v-if='isShow'></child>
    </keep-alive>
</div>
```

```js
<template id='tem'>
    <div>
        <input type="text" v-model='tex'>
    </div>
</template>
<script>
    const child = {
        template: "#tem",
        data () {
            return {
                tex: ''
            }
        }
    }
    const vm = new Vue({
        el: "#app",
        data: {
            msg: "this is a msg!",
            isShow: true,
            tex: ''
        },
        components: {
            child
        }
    })
</script>
```

**【注】**

> ```shell
> 当 v-if="false"时，组件不会被销毁卸载，而是进行了缓存
> ```

- **钩子函数**

`keep-alive` 包裹的组件停用时的钩子函数 `deactivated` 【一般在里面清除全局函数和定时器】

`keep-alive` 包裹的组件激活时的钩子函数 `activated` 

**【补充】**

> ```
> 动态组件可和<keep-alive>结合使用
> <keep-alive>
> 	<component :is='page'></component>
> </keep-alive>
> ```



# 33、vue中请求ajax--fetch

使用`fetch` 进行`ajax`请求

- **使用方法**

```js
# get请求
fetch(url,{  // url可拼接参数?参数1=值&参数2=值
    method: "GET", // 请求方式
}).then((res)=>res.json()).then((data)=>{
    // res 是一个Promise对象,需要转换成json对象
    // data 才是我们获取的数据
})

# post请求
fetch(url,{
    method: "POST", // 请求方式
    headers:{ // 请求头
        "token":localStorage.getItem('token'),
		"content-type":"apllication-xxx-urlencoded"
    },
    data:{} // post请求参数
}).then((res)=>res.json()).then((data)=>{
    // res 是一个Promise对象,需要转换成json对象
    // data 才是我们获取的数据
    if(res.status === 0){ // 请求没有错误
        // 在这里进行获取数据操作
    }
})
```

- **兼容性**

```js
fetch兼容性较差:
	使用promise不支持IE11及以下的浏览器，且在vue、react等脚手架中，配置babel es6转es5，也无法转换promise
```

**【解决方案】**

> ```
> 1、使用babel-polyfill插件
> 2、直接使用 git https://github.com/github/fetch
> 	基于原生的fetch封装的库，当有的浏览器不支持fetch时，转换成普通的xhr对象（内部集成了babel-polyfill）
> ```

# 34、vue中请求ajax--axios

`axios` 是一个基于`Promise` 用于**浏览器**和 `nodejs` 的 HTTP client

`axios` 是一个 封装好的第三方`ajax`请求的库

- **特点**

> ```
> 支持restful api 
> 支持promise 解决回到地狱
> 支持ajax请求拦截
> ```

- **使用方式**

  - 下载axios

  ```shell
  # 使用npm
  $ npm install axios
  
  # 使用CDN
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
  ```

  - get请求

  ```js
  // 引入模块
  const axios = require('axios');
  // 或者CDN引入
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
  
  
  axios.get('url?key=value',{
      headers: {} // 请求头
  }).then((response)=>{
      // 响应 成功
      if(response.data.statue === 0){ // 请求没有错误
          // axios请求的数据会被封装在data里
      	console.log(response.data);
      }
  }).catch((error)=>{
      // 响应 失败
      console.log(error);
  }).then(()=>{
      // 无论相应成功与否，最终都会执行该函数
  });
  
  
  // 上面的请求也可以通过下面params传递参数的方式实现
  axios.get('url', {
      headers: {
          // 请求头
      }
      params: { // params负责传递参数
          key1: value1,
          key2: value2
      }
  }).then((response)=>{
      // 响应 成功
      if(response.data.statue === 0){ // 请求没有错误
          // axios请求的数据会被封装在data里
      	console.log(response.data);
      }
  }).catch((error)=>{
      // 响应 失败
      console.log(error);
  }).then(()=>{
      // 无论相应成功与否，最终都会执行该函数
  });  
  
  
  // 使用async/await -- 添加async关键字到函数/方法前面就行
  async function getUser() {
    try {
      // 发送请求，response接收响应
      const response = await axios.get('url?key=value');
      console.log(response);
    } catch (error) {
      // 响应失败
      console.error(error);
    }
  }
  ```

  **【注】**`async/await` 是 ECMAScript 2017 的一部分，不支持Internet Explorer和旧版浏览器，因此请谨慎使用

  - post请求

  ```js
  // 引入模块
  const axios = require('axios');
  // 或者CDN引入
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
  
  axios.post('url', {
      key1: value1,
      key2: value2
  }).then((response)=>{
      if(response.data.statue === 0){ // 请求没有错误
          // axios请求的数据会被封装在data里
      	console.log(response.data);
      }
  }).catch((error)=>{
      console.log(error);
  });
  ```

  - axios方法

  ```js
  axios({
    method: 'post/get',
    url: 'url',
    data: {}, // post请求传递的参数
    params: {}, // get请求传递的参数
    headers: {} // 请求头
  }).then((response)=>{
      if(response.data.statue === 0){ // 请求没有错误
          // axios请求的数据会被封装在data里
      	console.log(response.data);
      }
  }).catch((error)=>{
      console.log(error);
  });
  ```

- **默认配置**

```js
// axios请求的baseURL
axios.defaults.baseURL = 'https://api.example.com';
// axios请求的请求头
axios.defaults.headers.common['Authorization'] = AUTH_TOKEN;
axios.defaults.headers.post['Content-Type'] = 'application/x-www-form-urlencoded';
```

- **创建实例请求（推荐使用）**

```js
const instance = axios.create({
  baseURL: 'https://some-domain.com/api/',
  timeout: 1000, // 超时
  headers: {'X-Custom-Header': 'foobar'} // 请求头
  ...
});
```

**【注】**

> ```js
> 好处: 可以批量做默认配置
> 使用:实例方法和直接使用axios方法一样
> 	instance.get();	
> 	instance.post();
> 	instance({
>         url: "xxx",
>         method: "post/get",
>         data: {},
>         params: {},
>         headers: {}
>         ...
>     });
> ```

- **axios拦截器**

```js
// axios请求拦截器
instance.interceptors.request.use(function (config) {
    // 拦截axios请求，并进行相应操作
    // return 返回请求信息【config: 请求相关信息配置】
    return config;
  }, function (error) {
    // axios请求失败时进行拦截，并进行相应操作
    return Promise.reject(error);
  });

// axios响应拦截器
instance.interceptors.response.use(function (response) {
    // http状态码为2xx时，执行该函数
    // 拦截响应，并进行相应操作
    // return 返回响应信息【response: 后端响应数据】
    return response;
  }, function (error) {
    // http状态码不为2xx时，执行该函数
    // 响应失败时进行拦截，并进行相应操作
    return Promise.reject(error);
  });
```

# 35、vue路由

**Vue Router:** 是 Vue.js 官方的路由管理器。

**功能:** 构建单页面应用（spa）

**前端路由:** 根据不同的path，显示不同的组件 

**渐进性框架:** 路由功能是以 vue 插件的形式 灌入Vue函数上 （vue.js核心包，没有路由）

**应用分析:** 

```
优势: 单页面应用，在切换路由时，不会重新加载另一个html，只是切换路由显示。隐藏、切换页面速度以及不同页面加载速度很快 
劣势: 对于seo不友好，爬虫无法爬取关键字，单页面应用一般都是基于webpack进行构建的，所以资源，都是在js中，爬虫不认识js （解决: vue,ssr服务端渲染）
```

- **引入**

  - CDN引入

  ```js
  <script src="https://unpkg.com/vue/dist/vue.js"></script>
  <script src="https://unpkg.com/vue-router/dist/vue-router.js"></script>
  ```

  - 模块化引入

  ```js
  import Vue from 'vue'
  import VueRouter from 'vue-router'
  
  Vue.use(VueRouter) // VueRouter灌入Vue中
  ```

  **【注】**CDN引入会自动灌入

- **初体验**

```html
<div id="app">
  <h1>Hello App!</h1>
  <p>
    <!-- 使用 router-link 组件来导航. -->
    <!-- 通过传入 `to` 属性指定链接. -->
    <!-- <router-link> 默认会被渲染成一个 `<a>` 标签 可以通过tag属性修改渲染 -->
    <router-link to="/foo">Go to Foo</router-link>
    <router-link to="/bar" tag:"button">Go to Bar</router-link>
  </p>
  <!-- 路由出口 -->
  <!-- 路由匹配到的组件将渲染在这里 -->
  <router-view></router-view>
</div>

<script>
    // 1. 定义 路由组件。可以从其他文件 import 进来
    const Foo = { template: '<div>foo</div>' }
    import Bar from 'url'
    // 2. 定义路由规则
    // 每个路由应该映射一个组件。
    const routes = [
        { path: '/foo', component: Foo },
        { path: '/bar', component: Bar }
    ]
    // 3. 创建 router 实例，然后传 `routes` 配置
    const router = new VueRouter({
        routes // (缩写) 相当于 routes: routes
    })
    // 4. 创建和挂载根实例。
    // 通过 router 配置参数注入路由，从而让整个应用都有路由功能
    const app = new Vue({
        router // (缩写) 相当于 router: router
    }).$mount('#app')
</script>
```



# 36、动态路由

我们有一个 `User` 组件，对于所有 ID 各不相同的用户，都要使用这个组件来渲染。那么，我们可以在 `vue-router` 的路由路径中使用“动态路径参数”(dynamic segment) 来达到这个效果

- **动态路由初体验**

```js
const User = {
  template: '<div>User<span>{{ $route.params.id }}<span></div>'
}

const router = new VueRouter({
  routes: [
    // 动态路径参数 以冒号开头
    { path: '/user/:id', component: User }
  ]
})

// 使用
<router-link to="/user/id值" tag:"button">Go to User</router-link>
```

**【注】路由模块会自动向Vue构造函数原型上灌入两个对象:  $route、$router**

**$route 存储了当前路由的基本信息**

**$router router实例信息**

> ```
> 动态路由 对应的值都会设置到 this.$route.params 中
> url中的查询参数 会设置到 this.$route.query 中
> $route.hash...
> ```

- **响应路由参数的变化**

当使用路由参数时，例如从 `/user/foo` 导航到 `/user/bar`，**原来的组件实例会被复用**。因为两个路由都渲染同个组件，比起销毁再创建，复用则显得更加高效。**不过，这也意味着组件的生命周期钩子不会再被调用**。

复用组件时，想对路由参数的变化作出响应的话，你可以简单地 watch (监测变化) `$route` 对象

```js
const User = {
  template: '...',
  watch: {
    $route(to, from) {
      // 对路由变化作出响应...
      // to 新路由
      // from 老路由
    }
  }
}
```



# 37、路由匹配

- **根路径匹配**

```js
{
  path:"/",
  component: "组件名"
}
// 一般会对根路径进行重定向
{
  path:"/",
  redirect: "/home"
}
```

- **捕获所有路由或 404 Not found 路由**

```js
{
  // 会匹配所有路径
  path: '*'
}
{
  // 会匹配以 `/user-` 开头的任意路径
  path: '/user-*'
}
```

**【注】通配符路由一般放在最后，一般用来做 404 Not found** 

```js
{
  path: "*",
  component: "Error" // 404 Not found
}
```

> 当使用一个*通配符*时，`$route.params` 内会自动添加一个名为 `pathMatch` 参数

```js
// 给出一个路由 { path: '/user-*' }
this.$router.push('/user-admin')
this.$route.params.pathMatch // 'admin'
```



# 38、嵌套路由

```js
const User = {
  template: `
    <div class="user">
      <h2>User {{ $route.params.id }}</h2>
      <router-view></router-view>
    </div>
  `
}

const router = new VueRouter({
  routes: [
    { path: '/user/:id', component: User,
      children: [
        {
          // 当 /user/:id/profile 匹配成功，
          // UserProfile 会被渲染在 User 的 <router-view> 中
          path: '/user/:id/profile',
          component: UserProfile
        },
        {
          // 当 /user/:id/posts 匹配成功
          // UserPosts 会被渲染在 User 的 <router-view> 中
          path: '/user/:id/posts',
          component: UserPosts
        }
      ]
    }
  ]
})
```

> 【注】当你访问 `/user/profile` 时，`User` 的出口是不会渲染任何东西，这是因为没有匹配到合适的子路由。如果你想要渲染点什么，可以提供一个 空的 子路由

```js
const router = new VueRouter({
  routes: [
    {
      path: '/user/:id', component: User,
      children: [
        // 当 /user/:id 匹配成功，
        // UserHome 会被渲染在 User 的 <router-view> 中
        { path: '/user/:id', component: UserHome },
        // ...其他子路由
      ]
    }
  ]
})
```



# 39、路由命名

通过一个名称来标识一个路由显得更方便一些，特别是在链接一个路由，或者是执行一些跳转的时候。你可以在创建 `Router` 实例的时候，在 `routes` 配置中给某个路由设置名称。 

> ```
> name="xxx" // 可以是中文，一般设置为英文
> ```

```js
const router = new VueRouter({
  routes: [
    {
      path: '/user',
      name: 'user',
      component: User
    }
  ]
})
// 跳转
<router-link :to="{ name: 'user'}">User</router-link>
<router-link :to="{ path: 'user'}">User</router-link>
```

- **传参**

  - name + params

  ```js
  # 跳转并传参 params
  <router-link :to="{ name: 'user', params: { userId: 123 }}">User</router-link>
  # 获取参数 $route.params
  // 优点: 隐式传参，不会放在url上
  // 缺点: 刷新后丢失
  // 【注】: { path: 'user', params: { userId: 123 }} 无效，参数传递不过去
  ```

  - path + query

  ```js
  # 跳转并传参 query
  <router-link :to="{ path: 'user', query: { userId: 123 }}">User</router-link>
  # 获取参数 $route.query
  // 优点: 刷新后不丢失
  // 缺点: 显式传参，参数暴露url上，不安全
  // 【注】: { name: 'user', query: { userId: 123 }} 可以传参，但不建议使用(不够语义化)
  ```

**【注】Vue路由跳转传参方式**

> ```
> 1、动态路由
> 2、name + params
> 3、path + query
> ```

# 40、编程式导航

除了使用 `<router-link>` 创建 a 标签来定义导航链接，我们还可以借助 `router` 的实例方法，通过编写代码来实现

- **router.push**

```
在 Vue 实例内部，你可以通过 $router 访问路由实例。因此你可以调用 this.$router.push。
```

> ```
> 使用 router.push 方法 会向 history 栈添加一个新的记录，所以，当用户点击浏览器后退按钮时，则回到之前的 URL。
> 
> 当点击 <router-link> 时，router.push方法会在内部调用，所以说，点击 <router-link :to="..."> 等同于调用 router.push(...)。
> ```

| 声明式                    | 编程式             |
| ------------------------- | ------------------ |
| `<router-link :to="...">` | `router.push(...)` |

```js
# router.push方法的参数和 router-link 中 to 的参数相同

// 字符串
router.push('/home')  //-->/home
// 对象
router.push({ path: '/home' })  //-->/home
// 命名的路由
router.push({ name: 'user', params: { userId: '123' }})  
//-->/user(没有动态路由)或者/user/123(有动态路由:userId)
// 带查询参数，变成 /register?plan=private
router.push({ path: '/register', query: { plan: 'private' }})
```

- **router.replace**

跟 `router.push` 很像，唯一的不同就是，它不会向 history 添加新记录，而是跟它的方法名一样 —— 替换掉当前的 history 记录

| 声明式                            | 编程式                |
| --------------------------------- | --------------------- |
| `<router-link :to="..." replace>` | `router.replace(...)` |

```js
# router.replace方法的参数和 router-link 中 to 的参数相同
```

- **router.go(n)**

这个方法的参数是一个整数，意思是在 history 记录中向前或者后退多少步

```js
// 在浏览器记录中前进一步，等同于 history.forward()
router.go(1)

// 后退一步记录，等同于 history.back()
router.go(-1)

// 刷新
router.go(0)

// 如果 history 记录不够用，那就默默地失败 不会报错，只是没有效果
router.go(-100)
router.go(100)
```



# 41、命名视图

同时 (同级) 展示多个视图，而不是嵌套展示，即一个路由对应多个视图

- **路由**

> 组件挂载使用components

```js
const router = new VueRouter({
  routes: [
    {
      path: '/',
      components: {
        default: Foo,
        a: Bar,
        b: Baz
      }
    }
  ]
})
```

- **\<router-view>**

**\<router-view>**和视图一一对应，如果**\<router-view>**没有 `name` 属性，则会去加载 `default` 视图

```html
<router-view class="view one"></router-view>
<router-view class="view two" name="a"></router-view>
<router-view class="view three" name="b"></router-view>
```



# 42、重定向和别名

- **重定向**

当用户访问 `/a`时，URL 将会被替换成 `/b`，然后匹配路由为` /b`

```js
# 从 /a 重定向到 /b
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: '/b' }
  ]
})

# 重定向的目标也可以是一个命名的路由
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: { name: 'foo' }}
  ]
})

# 也可以是一个方法，动态返回重定向目标
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: to => {
      // 方法接收 目标路由 作为参数
      // return 重定向的 字符串路径/路径对象
    }}
  ]
})
```

- **别名**

`/a` 的别名是 `/b`，意味着，当用户访问 `/b` 时，URL 会保持为 `/b`，但是路由匹配则为 `/a`，就像用户访问 `/a` 一样。

```js
# 增加alias属性
const router = new VueRouter({
  routes: [
    { path: '/a', component: A, alias: '/b' }
  ]
})
```

**【应用场景】当网站比较私密时，我们可以使用别名让别人无法真正获取到我们的路由**



# 43、路由组件传参

在组件中使用 `$route` 会使之与其对应路由形成**高度耦合**，从而使组件只能在某些特定的 URL 上使用，限制了其灵活性。

> 使用 `props` 将组件和路由解耦

```js
# 与动态路由结合进行传参，类比父传子
const User = {
  props: ['id'], // 组件添加props属性接收参数
  template: '<div>User {{ id }}</div>'
}
const router = new VueRouter({
  routes: [
    { path: '/user/:id', component: User, props: true }, // 路由规则添加 'props: true'

    // 对于包含命名视图的路由，你必须分别为每个命名视图添加 `props` 选项：
    {
      path: '/user/:id',
      components: { default: User, sidebar: Sidebar },
      props: { default: true, sidebar: false }
    }
  ]
})
```



# 44、路由模式

> ```
> 路由模式(mode):
> 	hash 模式 —— 使用 URL 的 hash 来模拟一个完整的 URL，于是当 URL 改变时，页面不会重新加载。(默认)
> 	history 模式 —— 这种模式充分利用 history.pushState API 来完成 URL 跳转而无须重新加载页面。
> ```

- **hash模式**

```js
# 原理
window.addEventListener("hashchange",(e)=>{
    // 根据hashchange 事件 来动态切换 不同组件
})
```

- **history模式**

```js
# 优点: 不会再有#存在
# 原理
	利用history.pushState()  h5新增api
```

**【注】**

> ```
> 此模式 需要 服务器 做配置
> bug: /写在主机后 代表 当前主机这个服务器 服务器软件  监听的根目录，不会解析为 index.html上的路由
>     所以会产生一个 404问题
> 解决: 服务配置 地址 '/' 重定向到 当前 index.html下（有vue，vueRouter）
> ```



# 45、导航守卫

**导航守卫** 主要用来通过跳转或取消的方式守卫导航，相当于钩子函数【**参数或查询的改变并不会触发进入/离开的导航守卫**】

- **全局守卫 -- 守卫所有路由**

  - 全局前置守卫--`router.beforeEach`

  ```js
  const router = new VueRouter({ ... })
  // 全局守卫绑定在VueRouter实例上
  router.beforeEach((to, from, next) => {
    // ...
  })
  ```

  **【参数 】**

  > ```js
  > # to 要进入的 目标路由对象
  > # from 即将离开的 当前路由对象
  > # next next()方法，负责放行和改变导航
  > ```

  **【next()】**

  > ```js
  > next() // 放行
  > next(false) // 中断当前的导航
  > next('/') 或者 next({ path: '/' }) // 跳转到一个不同的地址,参数和<router-link>的to属性相同
  > ```

  **【应用--登录鉴权】**

  ```js
  // 全局监听所有路由的变化
  router.beforeEach((to, from, next) => {
    if(to.fullPath === '/login'){ // 如果目标路由是登录
        next() // 放行
    }else{
        // 判断是否登录
        const access_token = localStorage.getItem('access_token') // 获取token(登录信息)
        if(access_token){ // 如果登录了
            next() // 放行
        }else{
            next('/login') // 未登录，跳转到登录
            /*next({ 带参数进行跳转，登录后可使用from跳转回原页面
                name:'登录',
                params: {
                    from: to.fullPath
                }*/
            })
        }
    }
  })
  ```

  

  - 全局解析守卫 -- `router.beforeResolve`
  - 全局后置钩子 -- `router.afterEach`

  ```js
  # 路由跳转后执行
  router.afterEach((to, from) => {
    // ...
  })
  ```

  

- **路由独享的守卫 -- 守卫某个路由**

  在路由配置上直接定义 `beforeEnter` 守卫

  ```js
  const router = new VueRouter({
    routes: [
      {
        path: '/foo',
        component: Foo,
        beforeEnter: (to, from, next) => {
          // ...
        }
      }
    ]
  })
  ```

- **组件内的守卫 -- 守卫组件的路由**

  在路由组件内直接定义路由导航守卫

  - **beforeRouteEnter、beforeRouteUpdate、beforeRouteLeave**

  ```js
  const Foo = {
    template: `...`,
  beforeRouteEnter (to, from, next) {
      // 目标路由还未被调用
      // 因为当守卫执行前，组件实例还没被创建，所以不能获取组件实例 this
    },
    beforeRouteUpdate (to, from, next) {
      // 在当前路由改变，但是该组件被复用时调用(动态路由)
      // 此时，组件实例已经被创建，可以访 this
    },
    beforeRouteLeave (to, from, next) {
      // 导航离开该组件的对应路由时调用
      // 可以访问组件实例 this
    }
  }
  ```
  
  

# 46、路由元信息

定义路由的时候可以配置 `meta` 字段，给路由添加一些我们自定义的信息

```js
const router = new VueRouter({
  routes: [
    {
      path: '/foo',
      component: Foo,
      children: [
        {
          path: 'bar',
          component: Bar,
          // a meta field
          meta: { requiresAuth: true } // 给路由添加自定义信息，requiresAuth 访问路由是否需要登录
        }
      ]
    }
  ]
})
```

**【注】`meta` 是 `$route` 上的属性，可以通过 `$route` 调用**

**【通过meta制作登录鉴权】并不是所以的页面都需要登录才可以查看，给路由添加meta属性，定义信息 requiresAuth 判断路由对应的页面是否需要登录**

```js
// 路由实例
const router = new VueRouter({
    routes: [
        {path: '/',redirect: '/home'},
        {path: '/home',name:'首页',component: Home,meta: {c: false}},
        {path: '/news',name:'新闻',component: News,meta: {requiresAuth: true}},
        {path: '/about',name: '关于我们',component: About,meta: {requiresAuth: true}},
        {path: '/login',name:'登录',component: Login,meta: {requiresAuth: false}}
    ]
})

// 全局监听所有路由的变化
router.beforeEach((to, from, next) => {
  if(to.meta.requiresAuth === false){ // 如果目标路由不需要登录
      next() // 放行
  }else{
      // 判断是否登录
      const access_token = localStorage.getItem('access_token') // 获取token(登录信息)
      if(access_token){ // 如果登录了
          next() // 放行
      }else{
          next('/login') // 未登录，跳转到登录
          /*next({ 带参数进行跳转，登录后可使用from跳转回原页面
              name:'登录',
              params: {
                  from: to.fullPath
              }*/
          })
      }
  }
})
```



# 47、基于路由的动态过渡

使用 **\<transition>** 包裹 **\<router-link>**

```html
<transition :name="transitionName">
  <router-view></router-view>
</transition>
```



# 48、数据获取

进入某个路由后，需要从服务器获取数据

- **导航完成之后获取**

> 先完成导航，然后在接下来的组件生命周期钩子中获取数据(created )

- **导航完成之前获取**

> 导航完成前，在路由进入的守卫中获取数据，在数据获取成功后执行导航(beforeRouteEnter)



# 49、滚动行为

使用前端路由，当切换到新路由时，想要页面滚到顶部，或者是保持原先的滚动位置，就像重新加载页面那样

**【注】 这个功能只在支持 `history.pushState` 的浏览器中可用**

创建一个 Router 实例，提供一个 `scrollBehavior` 方法

```js
const router = new VueRouter({
  routes: [...],
  scrollBehavior (to, from, savedPosition) {
    // return 期望滚动到哪个的位置
  }
})
```

**参数 `savedPosition` 当且仅当 `popstate` 导航 (通过浏览器的 前进/后退 按钮触发) 时才可用**

- **对于所有路由导航，简单地让页面滚动到顶部**

```js
scrollBehavior (to, from, savedPosition) {
  return { x: 0, y: 0 }
}
```

- **返回 `savedPosition`，在按下 后退/前进 按钮时，就会像浏览器的原生表现那样**

```js
scrollBehavior (to, from, savedPosition) {
  if (savedPosition) {
    return savedPosition
  } else {
    return { x: 0, y: 0 }
  }
}
```

- **模拟“滚动到锚点”的行为**

```js
scrollBehavior (to, from, savedPosition) {
  if (to.hash) {
    return {
      selector: to.hash
    }
  }
}
```



# 50、路由懒加载

**懒加载是指当路由匹配到时才会去加载对应的组件**

**一般home路由进行预加载，其他路由进行懒加载，这样可以提高home页的打开速度，其他页面只有路由跳转的时候，对应组件才会进行加载**

**【使用方法】**

```js
# 在路由配置文件中
// 开始不用进行引入，即import News from '@/views/News' 不用写，直接在路由中进行懒加载(引入)
{
    path: '/news',
    name: 'news',
    component: () => import('@/views/News') // /news路由进行懒加载
}
```



# 51、Vue CLI 脚手架

`Vue CLI` 是一个基于 `Vue.js` 进行快速开发的完整系统

- **下载**

```shell
$ npm install -g @vue/cli

# 检测
$ vue --version
```

- **项目构建**

> 1.1、在当前目录下 按住shift + 单机鼠标右键，在Powershell窗口里创建输入命令 `vue create 项目名称`
>
> 1.2、在当前目录下 按住shift + 单机鼠标右键，在Powershell窗口里创建输入命令 `vue ui`（可视化）

**【注】项目名称不能出现大写字母**

> 2、根据提示完成配置

**【注】如果选择css预编译 `sass` 且解析包选择是`node-sass`，经常会出现`node-sass`包下载失败，如果出现 `sass/scss` 代码会立即报错**

**【解决方案】**

```sh
$ cnpm i node-sass -D
```

- **项目目录结构**

```
-node-modules // 包文件
-public // 静态资源目录【不经过处理，原样输出，且使用绝对路径】
+src // 源码目录
  -assets // 静态资源目录(代码中的css、js、img)【会经过webpack优化处理，使用相对路径】
  -components // 公共组件目录
  -router // 路由配置目录
  -store // vuex文件
  -views // 路由组件目录
  -App.vue // 全局根组件
  -main.js // 入口函数
-.browserslistrc // 配置postCss,自动给css添加浏览器前缀规则
-.eslintrc.js // eslint的配置文件,检测代码规则，【常见的eslint规则:"https://www.jianshu.com/p/140d7cb0f904"】
-babel.config.js // babel配置文件,es6转es5
```

- **命令提示**

> ```shell
> $ npm run serve // 启动服务器
> $ npm run lint  // 格式化代码(自动规范代码格式)
> $ npm run build // 打包项目，生成dist文件夹，存放项目代码
> ```

- **es6模块化**

  **如果某个文件没有向外提供接口，那么这个文件就是接口，直接引入这个文件，就相当于这个文件的代码直接引入**

  - 导出

  ```js
  # 导出多个接口
  // a.js
  export const a = 10
  export const b = 20
  export const c = () => {
      console.log(111)
  }
  // 相当于导出一个对象
  {
      a: 10,
      b: 20,
      c: () => {
          console.log(111);
      }
  }
  // b.js
  const a = 10
  const b = 20
  const c = 40
  
  export {
    a,
    b,
    c
  }
  // 【注】必须分开定义，const a = 10 export {a: a}会报错
  
  # 导出一个接口
  // c.js
  export default xx // xx可以为数组、对象、函数...
  export default {
      a: 10,
      b: () => {
          console.log(123)
      }
  }
  ```

  - 引入

  ```js
  # import
  // a.js
  import { a, b, fn } from './a.js'  // 多接口: { a, b, fn } 为解构，可以直接使用
  
  // b.js
  import { a as aa, b as bb, c } // b.js中接口和a.js冲突，使用as 取别名
  
  // c.js
  // import 变量名 from '路径'
  import cjs from './c.js'
  
  // d.js
  // import * as 变量名 from '路径'
  // 把所有的接口都获取，放在obj里
  import * as obj from './d.js'
  ```

- **单文件组件 -- 即 .vue文件**

`webpack`**：**`vue-loader`解析`.vue`文件，自动解析成`vue`组件的语法

```vue
<template>
  <div>
	<!--存放html代码-->
  </div>
</template>

<script>
<!--存放js代码-->
export default {}
</script>

<style lang="scss" scoped>
<!--存放css/scss代码-->
</style>
```

- **封装和使用组件**

  - 封装和使用

  > 在`src/components`下定义公共组件
  >
  > 在`src/views`里的路由组件中引入并使用公共组件

  ```vue
  <template>
    <div>
      <组件名></组件名>
    </div>
  </template>
  <script>
  import 组件名 from 'url'
  export default {
    components: {
      组件名 // 组件注册
    }
  }
  </script>
  ```

  - 组件中的样式
    - 全局样式

    > 在`src/assets`下定义全局css样式
    >
    > 在`main.js`中引入

    ```js
    import 'url'
    ```

    - 组件内部样式

    > 在`.vue`  style里定义css样式
    >
    > **【lang: 使用的css预处理器】【scoped: 让style的样式 只针对当前标签有效】【/deep/: 穿透scoped的限制，选择器可以选中后代组件中的元素】**

    ```vue
    <style lang="scss" scoped>
        .homt /deep/ .box {}
    </style>
    ```

- **main.js -- 入口函数**

Vue项目有唯一的 `index.html`，Vue需要挂载到html文件上才能在浏览器上有效果

`main.js` 会自动在 `index.html` 上引入

我们按需引入，资源挂载都是在 `main.js`  上完成的，且在 `main.js` 中 引入的资源影响全局【相当于直接挂载到 index.html上】

**【注】在 `main.js` 里不仅可以引入js文件，还可以引入其他文件[css、img...]，这些专门由 `webpack` 来负责解析**

- **修改配置**

Vue项目是基于`webpack`进行构建，`webpack`配置文件默认是隐藏的

> 在根目录下新建配置文件 **vue.config.js** 
>
> 在该文件下修改一些配置

```js
# vue.config.js
const path  = require('path') // 引入path模块
function resolve(dir) { // 绝对路径
  return path.join(__dirname, dir)
}
module.exports = {
  devServer: { // 服务器相关配置
    port: 9527, // 修改端口号
    open: true, // 启动服务器后直接在默认浏览器打开
    proxy: { // 跨域配置
    }
  },
  lintOnSave: false,   //关闭 lint 【boolean | 'warning' | 'default' | 'error'】   
  chainWebpack(config) { // 配置路径别名
    config.resolve.alias
      .set('components', resolve('src/components'))
      .set('common', resolve('src/common'))
      .set('api', resolve('src/api'))
  }
}
```

- **vue插件**

**vue是渐进式框架，可以增加很多插件**

**【使用插件】**

```js
import Vue from 'vue'
// import 插件名 from '插件'
import VueRouter from 'vue-router' // 路由插件
// Vue.use(插件名)
Vue.use(VueRouter)
```

**【注】**

> **使用插件后，会自动往Vue构造函数原型上增加一些新的方法或者属性，扩展了Vue构造函数的功能（新的方法、一般名字开头会加$）**
>
> **在任意一个组件中就可以通过 this.$xx 使用新增的功能**



# 52、Vuex -- 管理状态

**Vuex 是一个专为 Vue.js 应用程序开发的 状态管理模式 。它采用集中式存储管理应用的所有组件的状态，并以相应的规则保证状态以一种可预测的方式发生变化。**

- **引入**

```sh
# 下载
$ npm install vuex --save
# 引入
import Vue from 'vue'
import Vuex from 'vuex'
Vue.use(Vuex)
```

**【注】Vuex 依赖 Promise**

如果浏览器不支持Promise(IE)，可以使用一个 `polyfill` 的库

```sh
npm install es6-promise --save # npm
# 在使用 Vuex 之前的一个地方添加:
import 'es6-promise/auto'
```

- **创建vuex配置文件**

```js
+src
  +store
    -index.js
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export default new Vuex.Store({
  state: { // 状态，存放数据
      num: 0,
      a: 10,
      b: 20
  },
  mutations: { // 改变状态的方法
      _addNum (state, {a, b}) { // 只有两个参数，参数一固定:state,即存储的状态,参数二为提交mutations传入的参数【传入复杂数据类型，可以进行解构】
          // 修改操作
          state.num = state.num + a - b
      },
      _reduceNum (state, n) {
          state.num -= n
      }
  },
  actions: { // 提交mutations
    addNum ( { commit } ) {
      commit('_addNum')
    },
    reduceNum ({ commit }, n) { // 第二个参数为传入的参数
      commit('_reduceNum', n)
    }
  },
  getters: { // 从state中派生的状态，相当于计算属性
    _num (state) {
      return state.num * 2
    }
  }
})

+src
  -main.js
import store from './store'
new Vue({
  ...
  store, // 注册
  ...
}).$mount('#app')
```

- **在组件中使用vuex -- 基础**

**【直接获取状态】**`this.$store.state.xxx`

**【提交mutation】**`this.$store.commit('mutation名', [参数])`

**【提交action】**`this.$store.dispatch('actions名')`

**【获取getters】**`this.$store.getters.xxx`

```js
methods: {
    add () {
        this.$store.commit('_addNum', {a: 10, b: 20}) // 参数一:mutations名,参数二:传入mutations的参数
    },
    reduce () {
        this.$store.dispatch('reduceNum') // 提交actions->提交mutations->改变state
    }
},
computed: { // 将state里的状态注册到计算属性上，组件中使用的时候直接写num即可【this.$store.state.num】
    num () {
        return this.$store.state.num
    }
    _num () {
        return this.$store.getters._num
    }
}
```

- **在组件中使用vuex -- 进阶**

**【助手函数】**

```sh
$ mapState // 方便获取state
$ mapMutations  // 方便获取mutations
$ mapActions  // 方便获取actions
$ mapGetters  // 方便获取getters
```

**【实例】**

```js
import { mapState, mapMutations } from 'vuex'
computed:{
    // ...mapState(['状态名'])
    ...mapState(['num', 'num2', 'num3']),
    // 自动创建了三个计算属性
	// 分别是 num、num2、num3，且依赖于store中的state中的num、num2、num3
    ...mapGetters(['_num', '_num2', '_num3'])
    // 自动创建了三个计算属性
	// 分别是 _num、_num2、_num3，且依赖于store中的getters中的_num、_num2、_num3
}

methods: {
    # 直接提交mutations
    // 提交mutations: addNum、reduceNum
    ...mapMutations(['_addNum', '_reduceNum']),
    add () {
        this._addNum ({a: 10, b:20}) // 这里可以直接传参
    },
    reduce () {
        this._reduceNum ()
    }
    // 也可以直接设置点击事件函数为'_addNum', '_reduceNum'
    # 通过actions提交mutations
    ...mapActions(['addNum', 'reduceNum'])
	add () {
        this.addNum ()
    },
    reduce () {
        this.reduceNum ()
    }
    // 也可以直接设置点击事件函数为'addNum', 'reduceNum'
}
```



# 53、Vuex -- 模块化开发

`store/index.js` 里会有很多状态和操作，都写在里面会不便于管理，所以将其放在外部引入

在不同的模块里编写不同的内容

![vuex](https://vuex.vuejs.org/vuex.png)

```js
+store
  -index.js
  -state.js
  -mutations.js
  -actions.js
  -getters.js

# store/index.js
import Vue from 'vue'
import Vuex from 'vuex'
import state from './state'
import mutations from './mutations'
import actions from './actions'
import getters from './getters'

Vue.use(Vuex)

export default new Vuex.Store({
  state,
  mutations,
  actions,
  getters
})
```

- **state**

存放状态

```js
# state.js
export default {
  num: 10
}
```

- **mutations**

提交 `mutation`，修改状态，内部代码不宜太繁琐，直接修改值

```js
# mutations.js
export default {
  _addNum (state,n) { // state即存储状态，n为传入的参数
    state.num += n
  },
  _reduceNum (state) {
    state.num--
  }
}
```

- **actions**

`Action` 类似于 `mutation`，通过提交 `mutation` 来修改状态，一些复杂的数据操作在`action` 中进行，简化了`mutation`里的操作

> Action 提交的是 mutation，而不是直接变更状态
>
> Action 可以包含任意异步操作(ajax请求)

```js
# action.js
export default {
  addNum (context) { // context就是store实例
    context.commit('_addNum', 5)
  },
  reduceNum ({ commit }) { // 解构
    commit('reduceNum')
  }
}
```

- **getters**

有时候我们需要从 store 中的 state 中派生出一些状态，相当于vuex中的计算属性

```js
# getters.js
export default {
  _num (state) { // state即存储状态
    return state.num * 2
  }
}
```

- **【modules】**

Vuex 允许将 store 分割成**模块（module）**。每个模块拥有自己的 state、mutation、action、getter、甚至是嵌套子模块

```js
+store
  +moduleA
    -moduleA.js
export default {
  state: ({ ... }),
  mutations: { ... },
  actions: { ... },
  getters: { ... }
}

+store
  +moduleA
    -moduleB.js
export default {
  state: ({ ... }),
  mutations: { ... },
  actions: { ... }
}

+store
  -index.js
import moduleA from './moduleA/moduleA.js'
import moduleB from './moduleA/moduleB.js'
const store = new Vuex.Store({
  modules: {
    a: moduleA,
    b: moduleB
  }
})
# 使用
store.state.a // -> moduleA 的状态
store.state.b // -> moduleB 的状态
```

**【模块内的选项也可以分开写】**

```js
+store
  +moduleA
    -index.js // 集合其他模块
    -state.js
    -mutations.js
    -actions.js
    -getters.js
# store>moduleA>index.js
import state from './state'
import actions from './actions'
import mutations from './mutations'
import getters from './getters'

export default {
  state,
  actions,
  mutations,
  getters
}

# store>index.js
import Vue from 'vue'
import Vuex from 'vuex'
import moduleA from './moduleA'

Vue.use(Vuex)

export default new Vuex.Store({
  modules: {
    a: moduleA
  }
})
```

- **命名空间**

默认情况下，模块内部的 `action`、`mutation` 和 `getter` 是注册在**全局命名空间**的

**缺点:** 这样使得多个模块能够对同一 `mutation` 或 `action` 作出响应

为了使模块具有更高的**封装度**和**复用性**，通过添加 `namespaced: true` 的方式使其成为带命名空间的模块。当模块被注册后，它的所有 `getter`、`action` 及 `mutation` 都会自动根据模块注册的路径调整命名

```js
# store>modules>moduleA>index.js
import state from './state'
import actions from './actions'
import mutations from './mutations'
import getters from './getters'
export default {
  namespaced: true, // 设置命名空间
  state,
  actions,
  mutations,
  getters
}
```

**【组件使用 -- 基础】**

```js
# 获取state a为模块名
this.$store.state.a.num
# 提交mutation
this.$store.commit('a/_addNum')
# 提交action
this.$store.dispatch('a/addNum')
# 获取getters
this.$store.getters['a/_num']
```

**【组件使用 -- 助手函数】**

```js
computed: {
  # 获取state
  ...mapState({ // 挂载计算属性a、b，值分别为模块a和b的num值
    a: state => state.a.num,
    b: state => state.b.num
  })
  # 获取getters
  ...mapGetters('a', { // a为模块名
    _num: '_num' // 第一个_num为变量名，第二个_num为a模块里的变量名
  }) // 挂载计算属性_num，值为a模块的_num
  # 或者
  ...mapGetters(['a/_num']),
    _num () {
      return this['a/_num']
  }
},
methods: {
  # 提交mutation
  ...mapMutations(['a/_addNum']),
  add (n) { // 提交mutation的函数
    this['a/addNum'](n)
  }
  # 提交action
  ...mapActions(['a/reduceNum'])
  reduce () { // 提交action的函数
    this['a/_reduceNum']()
  }
}
```



# 54、Vue常见UI组件库

- **移动端**
  - mint-ui
  - vant-ui【常用】
  - nut-ui
  
- **PC端**
  - element-ui【常用】
  - ivewi
  - ant-design-vue【常用】

- **element-ui**

  - 下载

  ```sh
  $ npm i element-ui -S
  ```

  - 引入

    - 完整引入

    ```js
    # main.js -- 一般用于大型项目，组件使用较多时
    import Vue from 'vue';
    import ElementUI from 'element-ui';
    import 'element-ui/lib/theme-chalk/index.css';
    import App from './App.vue';
    
    Vue.use(ElementUI);
    
    new Vue({
      el: '#app',
      render: h => h(App)
    });
    ```

    - 按需引入

    ```js
    # 安装babel插件
    $ npm install babel-plugin-component -D
    # 修改babel.config.js配置
    module.exports = {
      presets: [
        '@vue/cli-plugin-babel/preset'
      ],
      plugins: [
        [
          "component",
          {
            "libraryName": "element-ui",
            "styleLibraryName": "theme-chalk"
          }
        ]
      ]
    }
    
    # main.js 一般用于小型项目，减少内存开销
    import Vue from 'vue';
    import { Button, Select } from 'element-ui'; // 需要引入的组件
    import App from './App.vue';
    
    Vue.component(Button.name, Button);
    Vue.component(Select.name, Select);
    /* 或写为
     * Vue.use(Button)
     * Vue.use(Select)
     */
    
    new Vue({
      el: '#app',
      render: h => h(App)
    });
    ```

  - 使用

  ```html
  <el-button>默认按钮</el-button>
  ```

# 55、自定义插件

**插件是 Vue 全部实例新增的方法(属性)、组件（全局）、指令（全局）、过滤器（全局）等，扩展了构造函数的功能**

- **定义插件**

```js
# plugins > index.js
// 定义一个全局的插件
export default {
  install (Vue, Options) {
    //在这里写插件需要实现的功能
  }
}
```

> 创建组件

```js
# plugin.vue
<template>
  <div>
  </div>
</template>

<script>
</script>

<style lang="scss" scoped>
</style>

# plugins > index.js
# 引入插件组件对象
import Xxx from './plugin.vue'
// 定义一个全局的插件
export default {
  install (Vue, Options) {
    const X = Vue.extend(Xxx) // 根据插件组件对象生成组件构造器(构造函数)
    const XComponent = new X(); // 创建组件实例
    document.body.appendChild(loadingComponent.$mount().$el) // 将组件挂载到body上
    // loadingComponent.$mount().$el 即组件
    Vue.prototype.$fn = () => {} // 在Vue原型上挂载方法
    ...
  }
}
```

- **使用插件**

```js
# main.js
# 引入
import 插件名 from './plugins'
# 使用
Vue.use(插件名)
```

# 56、查缺补漏的语法知识

```
1、v-once指令    使页面上的某个元素只渲染一次，后面即使数据改变也不会重新渲染
2、ref属性       获取页面上的dom节点/组件  在mounted中  this.refs.xxx获取dom
3、provide/inject   多层组件之间传递数据
```


