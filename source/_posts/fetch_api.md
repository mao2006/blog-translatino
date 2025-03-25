---
title: 深入理解fetch api(1) --基础用法
date: 2024-10-20 10:45:10
tags: js
author: 弓弦叶
---

<div style="color:#FFB7C5">相信不少最近刚学习前端的小伙伴，使用的都是axios请求库。诚然，axios是一个高度封装的http请求库，易于上手使用，但是随着学习的深入，其较大的包体积和不适合长时间处理的问题日益显现，因此，笔者将目光投向了主流的fetch api, 也就有了这篇文章的主题</div>


## <span style="color:#FF6F91">请求用法</span>

<div style="color:#FFB7C5">这是最基础的fetch请求，注意，未声明请求方式的情况下，fetch发送的是get请求</div>

```javascript
fetch('https://api.example.com/data')
```

<div style="color:#FFB7C5">比如我们需要发送一个post请求，就需要使用fetch api的第二个参数</div>

```javascript
fetch('https://api.example.com/data',{
    method: 'post'
})
```

<div style="color:#FFB7C5">如果后端使用了jwt鉴权，我们需要将token放入请求头中，我们就可以这么操作</div>

```javascript
fetch('https://api.example.com/data',{
    method: 'post',
    headers: {
        Authorization: 'your_token'
    }
})
```

<div style="color:#FFB7C5">实际操作中, 我们需要向后端传递相关参数</div>
<div style="color:#FFB7C5">与axios不同，axios可以直接添加params:{}传递参数，fetch api不原生支持params选项，所以我们需要通过<span style = "color:yellow">手动拼接url</span>的方式传递params参数</div>
<div style="color:#FFB7C5">例如我们现在有这样的一个对象字面量</div>

```javascript
const data = {
    target: 1,
    from: 2,
}
```
<div style="color:#FFB7C5">我们可以使用javascript原生的<span style = "color:yellow">URLSearchParams构造函数</span>将其转化为查询字符串</div>
<div style="color:#FFB7C5">使用方法</div>

```javascript
const dataParams = new URLSearchParams(data).toString()
```

<div style="color:#FFB7C5">输出结果</div>

```
target=1&from=2
```
<div style="color:#FFB7C5">然后我们可以使用ES6新特性中的<span style = "color:yellow">模板字面量</span>拼接url</div>

```javascript
fetch(`https://api.example.com/data?${dataParams}`,{ //注意这里是反引号 `` 代表模板字面量 可以使用插值 ${}
    method: 'post',
    headers: {
        Authorization: 'your_token'
    }
})
```
<div style="color:#FFB7C5">这样我们就成功传递了params参数</div>

<div style="color:#FFB7C5">fetch api在传递body参数时与axios大同小异，但是多了一<span style = "color:yellow">手动序列化</span>的流程, 这里我们借用一下上面提到的data对象来演示</div>

```javascript
fetch('https://api.example.com/data', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(data) // 手动序列化
});
```


<div style="color:#FFB7C5">这段代码中，我们就能很直观的看出与axios的区别，首先是请求头中'Content-Type'声明了请求体中传递的是JSON格式的数据，然后通过JS原生的JSON对象中的stringfy方法转化为json格式的字符串，这两个步骤就是上文提到的<span style = "color:yellow">手动序列化</span>，这样我们也就达成了传递body参数的目的</div>

## <span style="color:#FF6F91">处理返回</span>

<div style="color:#FFB7C5">说完了发送请求，我们自然还要研究如何处理，不同于axios近乎傻瓜式的用法，fetch需要稍微复杂的处理</div>

<div style="color:#FFB7C5">fetch返回的是一个<span style = "color:yellow">promise对象</span>，最终会被解析为一个<span style = "color:yellow">response对象</span>，例如下面的代码</div>

``` javascript
const fetchPromise = fetch('https://api.example.com/data',{
    method: 'post',
    headers: {
        Authorization: 'your_token'
    }
})

fetchPromise.then(
    (response) => {
        console.log(response)
    }
)
```

<div style="color:#FFB7C5">response的结构为</div>

``` javascript
response {
    body: ReadableStream,
    bodyUsed: false,
    headers: Headers {
        "content-type": "application/json; charset=utf-8",
        "authorization": "your_token"
    },
    ok: true,
    redirected: false,
    status: 200,
    statusText: "OK",
    type: "basic",
    url: "https://api.example.com/data"
}
```

<div style="color:#FFB7C5">我们可以显式的获取一些状态，比如说状态码和ok(是否访问成功), 以及访问头</div>

<div style="color:#FFB7C5">但是注意，<span style = "color:yellow">body是一个流，不能一次性获取所有内容</span>，这里涉及到另一个异步操作，下面给出具体的代码</div>

```javascript
fetchPromise.then(response => {
    return response.json(); // 解析 JSON 数据 注意 这是一个异步操作 所以需要一个.then来读取
})
.then(data => {
    console.log(data); // 指向response.json()
}
```

<div style="color:#FFB7C5">这样我们就可以读取后端返回的内容了,但是还得注意的是，<span style = "color:yellow">除非网络请求本身出现问题（无法连接到服务器等），fetch不会主动的抛出一个错误，即使是请求失败（404和500），也会返回一个成功的promise</span>，这里就需要我们自己来从处理error, 下面给出简单的代码示例</div>

```javascript
fetchPromise
  .then(response => {
    if (!response.ok) {
      throw new Error('网络响应错误，状态码：' + response.status); //访问失败，抛出错误
    }
    return response.json();
  })
  .then(data => {
    console.log(data);
  })
  .catch((error) => {
    console.error('请求失败:', error); // 打印错误信息
  });
``` 

<div style="color:#FFB7C5">上述代码中，throw能让控制流转到最近的catch模块, 而new Error构造函数能创建一个错误对象，通过这种方式，我们可以成功的处理未捕捉到的请求错误问题</div>

<br><br>

### <div style="color:#FF6F91">综上即是fetch api的基础用法，但是实际的开发过程中，就算是高度封装的axios，我们也要进行进一步的封装以提升代码可读性，更别说是更加轻量化的fetch。下一篇博客，笔者将会以自己的项目为例来给出fetch的一套简易封装方案</div>

### <div style="color:#FF6F91">未完待续...</div>

### <div style="color:#FF6F91">了解了基础的fetch用法 下面我们来给出进阶的封装方法</div>

```typescript
interface FetchOptions {
    url: string,
    method: string,
    params?: any,
    body?: any,
    Authorization?: string
}

const fetchInstance = async (options: FetchOptions) => {
    const { url, method, params, body, Authorization } = options;
    const response = {
        status: false,
        data: null,
        errorMessage: ""
    };

    try {
        const completeURL = params ? url + "?" + new URLSearchParams(params).toString() : url;
        const resultPromise = await fetch(completeURL, {
            method: method,
            headers: {
                ...(Authorization ? { Authorization: Authorization } : {}),
                "Content-Type": "application/json"
            },
            ...(body ? { body: JSON.stringify(body) } : {})
        });

        if (!resultPromise.ok) {
            throw new Error("网络连接错误,状态码为" + resultPromise.status);
        }

        response.status = true;
        response.data = await resultPromise.json();
    } catch (error) {
        if (error instanceof Error) {
            response.errorMessage = error.message;
        }
    }

    return {
        response
    };
};

export { fetchInstance };
```

## 这是笔者封装的建议fetch接口 下面给出详细的解释

```typescript
  interface FetchOptions {
      url: string,
      method: string,
      params?: any,
      body?: any,
      Authorization?: string
  }
```
### 这一段定义了传入参数的类型防止传入错误影响网络请求


