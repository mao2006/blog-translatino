---
title: 样式隔离简介
date: 2024-10-18 12:26:40
tags: css
author: 弓弦叶
---


## <span style="color:#FF6F91">简介</span>
<div style="color:#FFB7C5">
众所周知，css在web前端中具有样式控制、布局设计等重要作用。但是我们经常会遇到一个问题，就是修改一个组件的样式时会不自觉的影响到别的组件,比如说覆盖了上个已写好的背景颜色。这个问题叫做样式冲突。正因为这个问题，也就引出的这篇博客的主题-<span style='color:yellow;font-size:20px'>样式隔离</span>。下面笔者就对比简介css module、tailwindcss、vue css scoped的样式隔离方案
</div>

## <span style="color:#FF6F91">CSS MODULE的样式隔离方案</span>
<div style="color:#FFB7C5">在一些项目中,我们常常会看到一些后缀名为.module.css的文件。笔者曾经思考过一个问题，.module.css和.css文件之间有什么区别。这个问题的答案也就指向样式隔离方案,下面我们来比较一下这两种的区别</div>
<br>
``` .css
.text-red {
    color: red;
}   
```

``` .module.css
.text-red {
    color: red;
}   
```

<div style="color:#FFB7C5">虽然这两段代码一模一样，但是实则其作用域存在非常大的区别</div>
<div style="color:yellow; font-size:25px">.css使用的是全局作用域，.module.css使用的是局部作用域</div>
<div style="color:#FFB7C5">这一段话也许会让你有点启发, 我们不妨继续深挖, 在js文件中我们导入这两种不同后缀的文件也不同，例如我们在导入.css时一般这么操作</div>

``` js
import ./style.css
```

<div style="color:#FFB7C5">但是如果我们以同样的方法导入.module.css，就会发生错误, 正确的导入方法应该是</div>

``` js
import styles from ./style.module.css
```

<div style="color:#FFB7C5">在使用时也自然有不同,我们以两个简单的vue文件示例</div>
``` vue
<template>
    <div class="text-red">123</div>
</template>

<script setup>

import ./style.css

</script>
```

``` vue
<template>
    <div :class="styles.text-red">123</div>
</template>

<script setup>

import styles from ./style.module.css

</script>
```

<div style="color:#FFB7C5">仔细对比,我们可以大致看出,css module更像是把类名封装在了一个对象字面量里，原来的类名是对象的键。但是真正的类名是经过了加工的类名，即键指向的值，而这个值在每个组件内都有不同的识别名，css module正是通过这种方式防止与其他部分的样式冲突的</div>


## <span style="color:#FF6F91">tailwindcss的样式隔离方案</span>
<div style="color:#FFB7C5">
众所周知, tailwindcss != css , 他是一个css框架。因此, tailwind没有提供, 也没必要提供样式隔离方案, 但是在tailwind的设计理念中包含着一定程度的样式隔离，我们可以从以下几个方面去理解
</div>

### <span style="color:#FF6F91">实用类</span>

```html
    <button class='btn'>按钮</button>
```
<div style="color:#FFB7C5">
在上面这一段代码中，btn就是一个实用类，一般情况下, 用户的需求都可以通过实用类得到解决，这样就可以避免用户直接修改全局样式所引起的样式冲突问题
</div>



### <span style="color:#FF6F91">即时生成</span>
<div style="color:#FFB7C5">
tailwindcss使用了<span style="color:yellow;font-size:25">即使生成(JIT)</span>模式，即只在使用时动态生成、编译需要的类，提高性能和效率的同时，也在一定程度上防止了样式冲突问题的发生
</div>

### <span style="color:#FF6F91">自定义样式</span>
<div style="color:#FFB7C5">开发者可以使用@apply将一系列实用类绑定到自定义的类名上，进一步封装了样式，加强了其隔离性</div>

## <span style="color:#FF6F91">vue css scopped样式隔离方案</span>
<div style="color:#FFB7C5">
在vue的style标签中添加scopped属性后，可以让组件的样式仅适用与该组件而不影响其他组件，以此来达到样式隔离的效果
</div>  

### <span style="color:#FF6F91">原理</span>
<div style="color:#FFB7C5">
与css module类似，使用scopped属性后，vue会为每个css选择器添加一个独特的属性，确保不会被其他组件影响
</div>  
<div style="color:#FFB7C5">
例如
</div>  
```vue
<style scoped>
.my-component {
    background-color: lightblue;
    color: white;
}
</style>
```
<div style="color:#FFB7C5">.my-component 可能会被转换为 .my-component[data-v-xxxxxx], 也就不会被全局样式所影响</div>

## <span style="color:#FF6F91">作用</span>
<div style="color:#FFB7C5">除了解决简述中的样式冲突问题, 样式隔离还有显式的好处</div>

### <span style="color:#FF6F91">提高可维护性</span>
<div style="color:#FFB7C5">传统的全局css样式往往是牵一发而动一身的，这给代码维护造成了很大的麻烦，而隔离了样式之后就能避免这一问题</div>

### <span style="color:#FF6F91">增强复用性</span>
<div style="color:#FFB7C5">复用是前端领域非常重要的一块，而样式隔离可以让复用组件的成本更低</div>

### <span style="color:#FF6F91">团队协作</span>
<div style="color:#FFB7C5">团队的不同成员可能会同时修改样式，样式隔离可以很好解决这个问题</div>