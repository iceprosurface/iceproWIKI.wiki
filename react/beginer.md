## 1. 概述（overview）

这个页面将会介绍如何从零开始使用react。

This page will tell you how to use react as a beginner.

## 2. 构建环境（environment structure）

### 2.1 chrome的react插件(the plugin of chrome for react)

我推荐你使用chrome插件来处理一些react的操作，因为依靠断点判断react的状态变化时困难且不方便的，通过chrome中心可以快速的获得插件，你可以在chrome的开发者工具中看到这个插件大概长这个样子:

I suggest you to use this plugin called `react` to treat some trouble of react,because watching a status on react is inconvenient by breakpoint. If you need , chrome`s plugin center is a better way.After Installation, this plugin look like following picture in chrome`s developer tools.

![react plugin](/react/image/react-plugin.jpg)

### 2.2 基础的html构建(basic usage of react)

首先，react是一个基于虚拟dom的js框架，他提供一种更加简单的方法更新和操作dom，所以，除了在引入基本的`react.js`后你还需要引入一个virtual-dom的文件也就是`react-dom.js`,除此以外，还有一个可选择的jsx，react有一种独有的语法，允许你在js中直接使用html标签，并结合js使用，这种特殊的语言被称作jsx。这里推荐讲所有的文件都引入。

At first ，react was a javasript framework which based on virtual-dom , he provided a simple way to update or operate dom, so that , you may import an virtual-dom file called `react-dom.js` except for `react.js`. In addition ，there is a optional syntax called `jsx` which is unique syntax in react. It allow you to straightly use html in javascript.Therefore,i suggest that every of file should be imported.

```html

```

