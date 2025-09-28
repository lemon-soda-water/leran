# nuxt.js

## 安装

### nuxi

  确保安装了 npx（npx 在 NPM 版本 5.2.0 默认安装了）：

  下载npx：

```shell
npm i npx -g
```

  或者升级npm

```shell
npm i npm -g
```

  然后使用npx

```bash
npx nuxi@latest init <project-name>
```

  或者用 yarn ：

```bash
yarn add nuxi@latest <project-name>
```

  如果出现`Error: Failed to download template from registry: fetch failed `

  先`ping raw.githubusercontent.com`是否连通

  如果不通，打开链接https://ipaddress.com/website/raw.githubusercontent.com

  找到对应的ip地址，修改电脑的host文件，新增下面一行如：

```host
185.199.108.133 raw.githubusercontent.com
```

> windows: C:\Windows\System32\drivers\etc\hosts
>
> mac: /etc/hosts

  添加完host后，再ping一下 `ping raw.githubusercontent.com` 是否连通

  它会让你进行一些选择:

1. 在集成的服务器端框架之间进行选择:

- None (Nuxt 默认服务器)
- [Express](https://github.com/expressjs/express)
- [Koa](https://github.com/koajs/koa)
- [Hapi](https://github.com/hapijs/hapi)
- [Feathers](https://github.com/feathersjs/feathers)
- [Micro](https://github.com/zeit/micro)
- [Fastify](https://github.com/fastify/fastify)
- [Adonis](https://github.com/adonisjs/adonis-framework) (WIP)

1. 选择您喜欢的 UI 框架:

- None (无)
- [Bootstrap](https://github.com/bootstrap-vue/bootstrap-vue)
- [Vuetify](https://github.com/vuetifyjs/vuetify)
- [Bulma](https://github.com/jgthms/bulma)
- [Tailwind](https://github.com/tailwindcss/tailwindcss)
- [Element UI](https://github.com/ElemeFE/element)
- [Ant Design Vue](https://github.com/vueComponent/ant-design-vue)
- [Buefy](https://github.com/buefy/buefy)
- [iView](https://github.com/iview/iview)
- [Tachyons](https://github.com/tachyons-css/tachyons)

1. 选择您喜欢的测试框架:

- None (随意添加一个)
- [Jest](https://github.com/facebook/jest)
- [AVA](https://github.com/avajs/ava)

1. 选择你想要的 Nuxt 模式 (`Universal` or `SPA`)
2. 添加 [axios module](https://github.com/nuxt-community/axios-module) 以轻松地将 HTTP 请求发送到您的应用程序中。
3. 添加 [EsLint](https://eslint.org/) 以在保存时代码规范和错误检查您的代码。
4. 添加 [Prettier](https://prettier.io/) 以在保存时格式化/美化您的代码。

当运行完时，它将安装所有依赖项，因此下一步是启动项目:

```bash
cd <project-name>
npm run dev
```

  应用现在运行在 http://localhost:3000 上运行。

  注意：Nuxt.js 会监听 `pages` 目录中的文件更改，因此在添加新页面时无需重新启动应用程序。

## 目录结构

### 资源目录

  资源目录 `assets` 用于组织未编译的静态资源如 `LESS`、`SASS` 或 `JavaScript`。

  *默认情况下 Nuxt 使用 vue-loader、file-loader 以及 url-loader 这几个 Webpack 加载器来处理文件的加载和引用。对于不需要通过 Webpack 处理的静态资源文件，可以放置在* `static` *目录中。*

### 组件目录

  组件目录 `components` 用于组织应用的 Vue.js 组件。Nuxt.js 不会扩展增强该目录下 Vue.js 组件，即这些组件不会像页面组件那样有 `asyncData` 方法的特性。

### 布局目录

  布局目录 `layouts` 用于组织应用的布局组件。

*若无额外配置，该目录不能被重命名。*

### 中间件目录

  `middleware` 目录用于存放应用的中间件。

### 页面目录

  页面目录 `pages` 用于组织应用的路由及视图。Nuxt.js 框架读取该目录下所有的 `.vue` 文件并自动生成对应的路由配置。

*若无额外配置，该目录不能被重命名。*

### 插件目录

  插件目录 `plugins` 用于组织那些需要在 `根vue.js应用` 实例化之前需要运行的 Javascript 插件。

### 静态文件目录

  静态文件目录 `static` 用于存放应用的静态文件，此类文件不会被 Nuxt.js 调用 Webpack 进行构建编译处理。服务器启动的时候，该目录下的文件会映射至应用的根路径 `/` 下。

**举个例子:** `/static/robots.txt` 映射至 `/robots.txt`

*若无额外配置，该目录不能被重命名。*

### Store 目录

`store` 目录用于组织应用的 [Vuex 状态树](http://vuex.vuejs.org/) 文件。 Nuxt.js 框架集成了 [Vuex 状态树](http://vuex.vuejs.org/) 的相关功能配置，在 `store` 目录下创建一个 `index.js` 文件可激活这些配置。

*若无额外配置，该目录不能被重命名。*

### nuxt.config.js 文件

`nuxt.config.js` 文件用于组织 Nuxt.js 应用的个性化配置，以便覆盖默认配置。

*若无额外配置，该文件不能被重命名。*

### package.json 文件

`package.json` 文件用于描述应用的依赖关系和对外暴露的脚本接口。

*该文件不能被重命名。*

### 别名

| 别名         | 目录                                                       |
| ------------ | ---------------------------------------------------------- |
| `~` 或 `@`   | [srcDir](https://www.nuxtjs.cn/api/configuration-srcdir)   |
| `~~` 或 `@@` | [rootDir](https://www.nuxtjs.cn/api/configuration-rootdir) |

  默认情况下，`srcDir` 和 `rootDir` 相同。

> **提示:** 在 `vue` 模板中, 如果你需要引入 `assets` 或者 `static` 目录, 使用 `~/assets/your_image.png` 和 `~/static/your_image.png`方式。

## 路由

  Nuxt的核心功能之一是文件系统路由。`pages/`目录中的每个Vue文件都会创建一个相应的URL（或路由），用于显示文件的内容。通过为每个页面使用动态导入，Nuxt利用代码分割来仅加载所需路由的最小量JavaScript。

  要在页面之间使用路由，我们建议使用[``](https://www.nuxtjs.cn/api/components-nuxt-link) 标签。

例如:

```html
<template>
  <nuxt-link to="/">首页</nuxt-link>
</template>
```

  如果你正在使用 [`app.vue`](https://nuxt.com.cn/docs/guide/directory-structure/app)，请确保使用 <NuxtPage />组件来显示当前页面：

```vue
// app.vue
<template>
  <div>
    <!-- 所有页面共享的标记，例如导航栏 -->
    <NuxtPage />
  </div>
</template>
```

  如果使用了app.vue组件，但是没有使用<NuxtPage />组件，那么页面是不会出现其他路由页面，也就是说，访问`localhost:3000/about`可能访问不到

  页面**必须有一个单一的根元素**，以允许页面之间的[路由过渡](https://nuxt.com.cn/docs/getting-started/transitions)，HTML 注释也被视为元素。

  这意味着当路由在服务器端渲染或静态生成时，你将能够正确地看到其内容，但当你在客户端导航到该路由时，路由之间的过渡将失败，你将看到该路由不会被渲染。

### 基础路由

  假设 `pages` 的目录结构如下：

```bash
pages/
--| user/
-----| index.vue
-----| one.vue
--| index.vue
```

  那么，Nuxt.js 自动生成的路由配置如下：

```js
router: {
  routes: [
    {
      name: 'index',
      path: '/',
      component: 'pages/index.vue'
    },
    {
      name: 'user',
      path: '/user',
      component: 'pages/user/index.vue'
    },
    {
      name: 'user-one',
      path: '/user/one',
      component: 'pages/user/one.vue'
    }
  ]
}
```

  在`page`文件夹下的文件会生成对应的路由，如

* ·`page/about.vue`文件生成的路由地址是`localhost:3000/about`
* `page/index.vue`文件生成的路由地址是`localhost/`
* `page/user/index.vue`文件生成的路由地址是`localhost/user`
* `page/user/one.vue`文件生成的路由地址是`localhost/user/one`

  **index.vue**是以所在文件夹的到`page`目录的路径为路由地址

### 动态路由

  在 Nuxt.js 里面定义带参数的动态路由，需要创建对应的**以下[ ]包裹**的 Vue 文件 或 目录。

  以下目录结构：

```bash
pages/
--| [slug]/
-----| comments.vue
-----| index.vue
--| users/
-----| [id].vue
--| index.vue
```

  Nuxt.js 生成对应的路由配置表为：

```js
router: {
  routes: [
    {
      name: 'index',
      path: '/',
      component: 'pages/index.vue'
    },
    {
      name: 'users-id',
      path: '/users/:id?',
      component: 'pages/users/[id].vue'
    },
    {
      name: 'slug',
      path: '/:slug',
      component: 'pages/[slug]/index.vue'
    },
    {
      name: 'slug-comments',
      path: '/:slug/comments',
      component: 'pages/[slug]/comments.vue'
    }
  ]
}
```

  你会发现名称为 `users-id` 的路由路径带有 `:id?` 参数，表示该路由是可选的。如果你想将它设置为必选的路由，需要在 `users/[id]` 目录内创建一个 `index.vue` 文件。

  以`[]`包裹的文件的路由路径是可选参数

  如果你想要一个参数是**可选的**，你必须将其放在双方括号中 - 例如，`~/pages/[[slug]]/index.vue` 或 `~/pages/[[slug]].vue` 将同时匹配 `/` 和 `/test`。

目录结构

```bash
-| pages/
---| index.vue
---| users-[group]/
-----| [id].vue
```

  可以通过 `$route` 对象在组件中访问 group/id：

  **pages/users-[group]/[id].vue**

```vue
<template>
  <p>{{ $route.params.group }} - {{ $route.params.id }}</p>
</template>
```

导航到 `/users-admins/123` 将渲染：

```html
<p>admins - 123</p>
```

  如果你想要使用 Composition API 访问路由，可以使用全局的 [`useRoute`](https://nuxt.com.cn/docs/api/composables/use-route) 函数，它允许你像 Options API 中的 `this.$route` 一样访问路由。

```vue
<script setup lang="ts">
const route = useRoute()

if (route.params.group === 'admins' && !route.params.id) {
  console.log('警告！确保用户已经通过身份验证！')
}
</script>
```

  命名的父级路由将优先于嵌套的动态路由。对于 `/foo/hello` 路由，`~/pages/foo.vue` 将优先于 `~/pages/foo/[slug].vue`。:br 使用 `~/pages/foo/index.vue` 和 `~/pages/foo/[slug].vue` 来匹配不同页面的 `/foo` 和 `/foo/hello`。

### 全匹配路由

  如果你需要一个全匹配路由，你可以创建一个名为 `[...slug].vue` 的文件。这将匹配该路径下的**所有**路由。

```vue
// pages/[...slug].vue
<template>
  <p>{{ $route.params.slug }}</p>
</template>
```

  导航到 `/hello/world` 将渲染：

```html
<p>["hello", "world"]</p>
```

### 嵌套路由

你可以使用 `<NuxtPage>` 显示[嵌套路由](https://next.router.vuejs.org/guide/essentials/nested-routes.html)。

示例：

目录结构

```bash
-| pages/
---| parent/
------| child.vue
---| parent.vue
```

这个文件树将生成以下路由：

```js
[
  {
    path: '/parent',
    component: '~/pages/parent.vue',
    name: 'parent',
    children: [
      {
        path: 'child',
        component: '~/pages/parent/child.vue',
        name: 'parent-child'
      }
    ]
  }
]
```

要显示 `child.vue` 组件，你需要在 `pages/parent.vue` 中插入 `<NuxtPage>` 组件：

**pages/parent.vue**

```html
<template>
  <div>
    <h1>我是父视图</h1>
    <NuxtPage :foobar="123" />
  </div>
</template>
```

### 子路由键

  如果你想要更多地控制 `<NuxtPage>` 组件何时重新渲染（例如，用于过渡效果），你可以通过 `pageKey` 属性传递字符串或函数，或者通过 `definePageMeta` 定义 `key` 值：

**pages/parent.vue**

```html
<template>
  <div>
    <h1>我是父视图</h1>
    <NuxtPage :page-key="route => route.fullPath" />
  </div>
</template>
```

或者：

**pages/child.vue**

```html
<script setup lang="ts">
definePageMeta({
  key: route => route.fullPath
})
</script>
```

### 导航

要在应用程序的页面之间导航，应该使用 [``](https://nuxt.com.cn/docs/api/components/nuxt-link) 组件。

该组件包含在 Nuxt 中，因此你无需像其他组件一样导入它。

链接到 `pages` 文件夹中的 `index.vue` 页面的简单示例：

```html
<template>
  <NuxtLink to="/">首页</NuxtLink>
</template>
```

  NuxtLink组件将被渲染成a链接，那么是否可以在页面中直接使用a标签进行跳转？

  不行，因为使用a标签进行跳转，页面会刷新，使用NuxtLink组件不会

### 编程式导航

  Nuxt 3 允许通过 `navigateTo()` 实用程序方法进行编程式导航。使用此实用程序方法，你将能够以编程方式引导用户在应用程序中导航。这对于从用户处获取输入并在应用程序中动态地引导他们非常有用。在此示例中，我们有一个名为 `navigate()` 的简单方法，当用户提交搜索表单时调用该方法。

  **注意：**确保始终在 `navigateTo` 上使用 `await` 或从函数返回其结果。

```vue
<template>
  关于页面
  <button @click = "clickHandle">点击</button>
</template>

<script setup lang="ts">

const clickHandle = () => {
  navigateTo({
    path: '/user/5',
  })
}

</script>
```

### 自定义路由

  随着应用程序变得越来越大和复杂，你的路由可能需要更多的灵活性。因此，Nuxt 以不同的方式直接暴露了路由、路由和路由器选项，以供定制。

  通过使用 [路由选项](https://nuxt.com.cn/docs/guide/going-further/custom-routing#router-options)，你可以选择性地覆盖或扩展你的路由，使用一个接受扫描到的路由并返回自定义路由的函数。

如果返回 `null` 或 `undefined`，Nuxt 将回退到默认路由（对于修改输入数组非常有用）。

**app/router.options.ts**

```ts
import type { RouterConfig } from '@nuxt/schema'

// https://router.vuejs.org/api/interfaces/routeroptions.html
export default <RouterConfig> {
  routes: (_routes) => [
    // _routes 是之前已有的路由
    ..._routes,
    {
      name: 'home',
      path: '/',
      component: () => import('~/pages/home.vue').then(r => r.default || r)
    }
  ],
}
```

## 布局

### app.vue

  默认情况下，Nuxt 将把这个文件视为**入口点**，并为应用程序的每个路由渲染其内容。

**app.vue**

```vue
<template>
  <div>
   <h1>欢迎来到首页</h1>
  </div>
</template>
```

  如果你熟悉 Vue，你可能会想知道 `main.js` 在哪里（通常用于创建 Vue 应用的文件）。Nuxt 在幕后完成了这个操作。

### 组件

  大多数组件是可重用的用户界面部件，如按钮和菜单。在 Nuxt 中，你可以在 [`components/`](https://nuxt.com.cn/docs/guide/directory-structure/components) 目录中创建这些组件，它们将自动在整个应用程序中可用，无需显式地导入。

  **app.vue**

```vue
<template>
  <div>
    <h1>欢迎来到首页</h1>
    <AppAlert>
      这是一个自动导入的组件。
    </AppAlert>
  </div>
</template>
```

  **components/AppAlert.vue**

```vue
<template>
  <span>
    <slot />
  </span>
</template>
```

### layouts

  布局是页面的包装器，包含了多个页面的共同用户界面，如页眉和页脚。布局是使用 `<slot />` 组件来显示**页面**内容的 Vue 文件。`layouts/default.vue` 文件将被默认使用。自定义布局可以作为页面元数据的一部分进行设置。

通过在 [`app.vue`](https://nuxt.com.cn/docs/guide/directory-structure/app) 中添加 [`layout`](https://nuxt.com.cn/docs/api/components/nuxt-layout)，可以启用布局：

**app.vue**

```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

使用布局时：

- 在页面中使用 [definePageMeta](https://nuxt.com.cn/docs/api/utils/define-page-meta) 设置 `layout` 属性。
- 设置 `<NuxtLayout>` 的 `name` 属性。

  如果你的应用程序只有一个布局，我们建议使用 [`app.vue`](https://nuxt.com.cn/docs/guide/directory-structure/app) 和 [``](https://nuxt.com.cn/docs/api/components/nuxt-page)。

**layouts/default.vue**

```vue
<template>
  <div>
    <AppHeader />
    <slot />
    <AppFooter />
  </div>
</template>
```

**pages/index.vue**

```vue
<template>
  <div>
    <h1>欢迎来到首页</h1>
    <AppAlert>
      这是一个自动导入的组件。
    </AppAlert>
  </div>
</template>
```

**pages/about.vue**

```vue
<template>
  <section>
    <p>此页面将显示在 /about 路由。</p>
  </section>
</template>
```

#### 默认布局

  添加 `~/layouts/default.vue`：

  **layouts/default.vue**

```vue
<template>
  <div>
    <p>一些在所有页面之间共享的默认布局内容</p>
    <slot />
  </div>
</template>
```

  在布局文件中，页面的内容将显示在 `<slot />` 组件中。

#### 命名布局

  **目录结构**

```bash
-| layouts/
---| default.vue
---| custom.vue
```

然后你可以在页面中使用 `custom` 布局：

**pages/about.vue**

```vue
<script setup lang="ts">
definePageMeta({
  layout: 'custom'
})
</script>
```

  你可以直接通过 [``](https://nuxt.com.cn/docs/api/components/nuxt-layout) 的 `name` 属性覆盖所有页面的默认布局：

**app.vue**

```vue
<script setup lang="ts">
// 可以基于 API 调用或登录状态进行选择
const layout = "custom";
</script>

<template>
  <NuxtLayout :name="layout">
    <NuxtPage />
  </NuxtLayout>
</template>
```

#### 动态更改布局

  还可以使用 [`setPageLayout`](https://nuxt.com.cn/docs/api/utils/set-page-layout) 辅助函数动态更改布局：

```vue
<script setup lang="ts">
function enableCustomLayout () {
  setPageLayout('custom')
}
definePageMeta({
  layout: false,
});
</script>

<template>
  <div>
    <button @click="enableCustomLayout">更新布局</button>
  </div>
</template>
```

### 在每个页面上覆盖布局

  如果你使用页面，可以通过设置 `layout: false`，然后在页面内部使用 `<NuxtLayout>` 组件来完全控制布局。

  设置`layout: false`，`app.vue`组件的<NuxtLatout>就不会被渲染

**pages/index.vue**

```vue
<script setup lang="ts">
definePageMeta({
  layout: false,
})
</script>

<template>
  <div>
    <NuxtLayout name="custom">
      <template #header> 一些页眉模板内容。 </template>

      页面的其余部分
    </NuxtLayout>
  </div>
</template>
```

**layouts/custom.vue**

```vue
<template>
  <div>
    <header>
      <slot name="header">
        默认页眉内容
      </slot>
    </header>
    <main>
      <slot />
    </main>
  </div>
</template>
```

## seo

### 默认值

Nuxt提供了合理的默认值，如果需要的话，你可以进行覆盖。

**nuxt.config.ts**

```ts
export default defineNuxtConfig({
  app: {
    head: {
      charset: 'utf-8',
      viewport: 'width=device-width, initial-scale=1',
    }
  }
})
```

  在你的 [`nuxt.config.ts`](https://nuxt.com.cn/docs/guide/directory-structure/nuxt.config) 文件中提供 [`app.head`](https://nuxt.com.cn/docs/api/nuxt-config#head) 属性，可以自定义整个应用的头部。

  该方法不允许你提供响应式数据。我们建议在 `app.vue` 中使用 `useHead()`。

  为了使配置更简单，可以使用快捷方式：`charset` 和 `viewport`。你还可以在 [类型](https://nuxt.com.cn/docs/getting-started/seo-meta#types) 中提供下面列出的任何键。

### useHead()

  [`useHead`](https://nuxt.com.cn/docs/api/composables/use-head) 组合函数允许你以编程和响应式的方式管理头部标签，它由 [Unhead](https://unhead.unjs.io/) 提供支持。

 和所有组合函数一样，它只能在组件的 `setup` 和生命周期钩子中使用。

**app.vue**

```vue
<script setup lang="ts">
useHead({
  title: '我的应用',
  meta: [
    { name: 'description', content: '我的神奇网站。' }
  ],
  // 设置 body 的属性
  bodyAttrs: {
    class: 'test'
  },
  script: [ { innerHTML: 'console.log(\'Hello world\')' } ]
})
</script>
```

### useHeadSafe()

  `useHeadSafe` 组合函数是对 [`useHead`](https://nuxt.com.cn/docs/api/composables/use-head) 组合函数的包装，它限制了输入值只能是安全的。

  可以像 [`useHead`](https://nuxt.com.cn/docs/api/composables/use-head) 一样传递所有相同的值：

```ts
useHeadSafe({
  script: [
    { id: 'xss-script', innerHTML: 'alert("xss")' }
  ],
  meta: [
    { 'http-equiv': 'refresh', content: '0;javascript:alert(1)' }
  ]
})
// 将安全地生成以下内容
// <script id="xss-script"></script>
// <meta content="0;javascript:alert(1)">
```

### useSeoMeta()

  [`useSeoMeta`](https://nuxt.com.cn/docs/api/composables/use-seo-meta) 组合函数允许你将站点的SEO元标签定义为一个扁平的对象，并提供完整的TypeScript支持。

  这有助于避免拼写错误和常见错误，比如使用 `name` 而不是 `property`。

**app.vue**

```vue
<script setup lang="ts">
useSeoMeta({
  title: '我的神奇网站',
  ogTitle: '我的神奇网站',
  description: '这是我的神奇网站，让我来告诉你关于它的一切。',
  ogDescription: '这是我的神奇网站，让我来告诉你关于它的一切。',
  ogImage: 'https://example.com/image.png',
  twitterCard: 'summary_large_image',
})
</script>
```

### 组件

Nuxt提供了`<Title>`、`<Base>`、`<NoScript>`、`<Style>`、`<Meta>`、`<Link>`、`<Body>`、`<Html>`和`<Head>`组件，让你可以直接在组件的模板中与元数据进行交互。

由于这些组件名称与原生HTML元素相匹配，在模板中将它们大写非常重要。

`<Head>` 和 `<Body>` 可以接受嵌套的元标签（出于美观的原因），但这对最终HTML中嵌套的元标签的渲染位置没有影响。

**app.vue**

```vue
<script setup lang="ts">
const title = ref('你好，世界')
</script>

<template>
  <div>
    <Head>
      <Title>{{ title }}</Title>
      <Meta name="description" :content="title" />
      <Style type="text/css" children="body { background-color: green; }" />
    </Head>

    <h1>{{ title }}</h1>
  </div>
</template>
```

### titleTemplate

  你可以使用 `titleTemplate` 选项来提供一个动态模板，以自定义站点的标题，例如在每个页面的标题中添加站点名称。

  `titleTemplate` 可以是一个字符串，其中 `%s` 会被标题替换，也可以是一个函数。

  如果你想使用一个函数（以获得更多的控制），那么它不能在 `nuxt.config` 中设置，而是建议在 `app.vue` 文件中设置，这样它将适用于你站点上的所有页面：

**app.vue**

```vue
<script setup lang="ts">
useHead({
  titleTemplate: (titleChunk) => {
    return titleChunk ? `${titleChunk} - 网站名称` : '网站名称';
  }
})
</script>
```

  在根组件中使用`titleTemplate`，在其他页面中会调用根组件的`titleTemplate`，如果其他页面没有设置title，那么就返回  `网站名称`  。

### body标签

  可以在适用的标签上使用 `tagPosition: 'bodyClose'` 选项将它们附加到 `<body>` 标签的末尾。

```vue
<script setup lang="ts">
useHead({
  script: [
    {
      src: 'https://third-party-script.com',
      // 有效选项为：'head' | 'bodyClose' | 'bodyOpen'
      tagPosition: 'bodyClose'
    }
  ]
})
</script>
```

## mate

### definePageMate()

  在你的[`pages/`目录](https://nuxt.com.cn/docs/guide/directory-structure/pages)下，你可以使用`definePageMeta`和[`useHead`](https://nuxt.com.cn/docs/api/composables/use-head)来根据当前路由设置元数据。

  例如，你可以先设置当前页面的标题（这是在构建时通过宏提取的，因此不能动态设置）：

pages/some-page.vue

```vue
<script setup lang="ts">
definePageMeta({
  title: '某个页面'
})
</script>
```

  然后在你的布局文件中，你可以使用之前设置的路由元数据：

**layouts/default.vue**

```vue
<script setup lang="ts">
const route = useRoute()

useHead({
  meta: [{ property: 'og:title', content: `应用名称 - ${route.meta.title}` }]
})
</script>
```

## 环境变量

### useRuntimeConfig

  使用 useRuntimeConfig 组合函数访问运行时配置变量。

**app.vue**

```vue
<script setup lang="ts">
const config = useRuntimeConfig()
</script>
```

**server/api/foo.ts**

```ts
export default defineEventHandler((event) => {
  const config = useRuntimeConfig(event)
})
```

### 定义运行时配置

  下面的示例展示了如何设置一个公共 API 基础 URL 和一个只在服务器端可访问的秘密 API 令牌。

  我们应该始终在 `nuxt.config` 中定义 `runtimeConfig` 变量。

**nuxt.config.ts**

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    // 私有密钥仅在服务器端可用
    apiSecret: '123',

    // 对客户端暴露的公共密钥
    public: {
      apiBase: process.env.NUXT_PUBLIC_API_BASE || '/api'
    }
  }
})
```

  需要在服务器端可访问的变量直接添加在 `runtimeConfig` 中。需要在客户端和服务器端都可访问的变量在 `runtimeConfig.public` 中定义。

### 访问运行时配置

要访问运行时配置，我们可以使用 `useRuntimeConfig()` 组合函数：

**server/api/test.ts**

```ts
export default defineEventHandler((event) => {
  const config = useRuntimeConfig(event)

  // 访问公共变量
  const result = await $fetch(`/test`, {
    baseURL: config.public.apiBase,
    headers: {
      // 访问私有变量（仅在服务器端可用）
      Authorization: `Bearer ${config.apiSecret}`
    }
  })
  return result
}
```

在这个示例中，由于 `apiBase` 在 `public` 命名空间中定义，它在服务器端和客户端都可以访问，而 `apiSecret` **只能在服务器端访问**。

### 环境变量

  可以使用以 `NUXT_` 为前缀的匹配环境变量名称来更新运行时配置的值。

  Nuxt CLI 内置支持在开发、构建和生成过程中读取 `.env` 文件。但是当您运行构建后的服务器时，**不会读取您的 `.env` 文件**。

  运行时配置值会在运行时根据匹配的环境变量自动替换。

有两个关键要求：

1. 您希望的变量必须在 `nuxt.config` 中定义。这样可以确保任意的环境变量不会暴露给应用程序代码。
2. 只有特定命名的环境变量可以覆盖运行时配置属性。也就是说，以 `NUXT_` 开头的大写环境变量，使用 `_` 分隔键和大小写变化。

**示例**

**.env**

```sh
NUXT_API_SECRET=api_secret_token
NUXT_PUBLIC_API_BASE=https://nuxtjs.org
```

**nuxt.config.ts**

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    apiSecret: '', // 可以由 NUXT_API_SECRET 环境变量覆盖
    public: {
      apiBase: '', // 可以由 NUXT_PUBLIC_API_BASE 环境变量覆盖
    }
  },
})
```

### 使用 .env 文件

我们可以在 `.env` 文件中设置环境变量，以便在**开发**和**构建/生成**过程中可以访问它们。

**.env**

```properties
NUXT_PUBLIC_API_BASE = "https://api.localhost:5555"
NUXT_API_SECRET = "123"
```

  在 `.env` 文件中设置的任何环境变量在**开发**和**构建/生成**过程中可以通过 `process.env` 在 Nuxt 应用中访问。

在**生产运行时**中，你应该使用平台环境变量，而不是使用 `.env` 文件。

### app.config.ts

使用App Config文件在应用程序中公开响应式配置。

Nuxt 3提供了一个`app.config`配置文件，可以在应用程序中公开响应式配置，并在运行时通过生命周期或使用nuxt插件进行更新，同时还可以使用HMR（热模块替换）进行编辑。

你可以使用`app.config.ts`文件轻松提供运行时应用程序配置。它可以是`.ts`、`.js`或`.mjs`扩展名之一。

**app.config.ts**

```ts
export default defineAppConfig({
  foo: 'bar'
})
```

要将配置和环境变量公开给应用程序的其他部分，你需要在`app.config`文件中定义配置。

**app.config.ts**

```ts
export default defineAppConfig({
  theme: {
    primaryColor: '#ababab'
  }
})
```

当将`theme`添加到`app.config`中时，Nuxt使用Vite或webpack来打包代码。我们可以使用[`useAppConfig`](https://nuxt.com.cn/docs/api/composables/use-app-config)组合函数在服务器渲染页面和浏览器中普遍访问`theme`。

**pages/index.vue**

```vue
<script setup>
const appConfig = useAppConfig()

console.log(appConfig.theme)
</script>
```

## 获取数据

Nuxt 提供了组合函数来处理应用程序中的数据获取。

Nuxt 提供了两个组合函数和一个内置库，用于在浏览器或服务器环境中执行数据获取：`useFetch`、[`useAsyncData`](https://nuxt.com.cn/docs/api/composables/use-async-data) 和 `$fetch`。

简而言之：

- [`useFetch`](https://nuxt.com.cn/docs/api/composables/use-fetch) 是在组件设置函数中处理数据获取的最简单方法。
- [`$fetch`](https://nuxt.com.cn/docs/api/utils/dollarfetch) 可以根据用户交互进行网络请求。
- [`useAsyncData`](https://nuxt.com.cn/docs/api/composables/use-async-data) 结合 `$fetch`，提供了更精细的控制。

`useFetch` 和 `useAsyncData` 共享一组常见的选项和模式

### useFetch

[`useFetch`](https://nuxt.com.cn/docs/api/composables/use-fetch) 组合函数是执行数据获取的最简单的方法。

**app.vue**

```vue
<script setup lang="ts">
const { data: count } = await useFetch('/api/count')
</script>

<template>
  页面访问量：{{ count }}
</template>
```

这个组合函数是 [`useAsyncData`](https://nuxt.com.cn/docs/api/composables/use-async-data) 组合函数和 `$fetch` 工具的封装。

### $fetch

Nuxt 包括了 `ofetch` 库，并且作为全局别名 `$fetch` 自动导入到应用程序中。它是 `useFetch` 在幕后使用的工具。

```ts
const users = await $fetch('/api/users').catch((error) => error.data)
```

请注意，仅使用 `$fetch` 将不会提供 [网络请求重复和导航阻止](https://nuxt.com.cn/docs/getting-started/data-fetching#why-using-specific-composables)。建议在提交数据到事件处理程序时使用 `$fetch`，在客户端逻辑中使用，或与 `useAsyncData` 结合使用。

`ofetch` 库是基于 [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) 构建的，并为其添加了便利功能：

- 在浏览器、Node 或 worker 环境中的使用方式相同
- 自动解析响应
- 错误处理
- 自动重试
- 拦截器

### useAsyncData

`useAsyncData` 组合函数负责封装异步逻辑并在解析完成后返回结果。

事实上，`useFetch(url)` 几乎等同于 `useAsyncData(url, () => $fetch(url))` - 它是为最常见的用例提供的开发者体验糖。

在某些情况下，使用 [`useFetch`](https://nuxt.com.cn/docs/api/composables/use-fetch) 组合函数是不合适的，例如当 CMS 或第三方提供自己的查询层时。在这种情况下，您可以使用 [`useAsyncData`](https://nuxt.com.cn/docs/api/composables/use-async-data) 来封装您的调用，并仍然保持组合函数提供的好处。

[`useAsyncData`](https://nuxt.com.cn/docs/api/composables/use-async-data) 的第一个参数是用于缓存第二个参数（查询函数）的响应的唯一键。如果直接传递查询函数，则可以忽略该参数。在这种情况下，它将自动生成。

```ts
const { data, error } = await useAsyncData('users', () => myGetFunction('users'))
```

由于自动生成的键仅考虑调用 `useAsyncData` 的文件和行，因此建议始终创建自己的键以避免不需要的行为，如果您正在创建自己的自定义组合函数并封装 `useAsyncData`。

```ts
const id = ref(1)

const { data, error } = await useAsyncData(`user:${id.value}`, () => {
  return myGetFunction('users', { id: id.value })
})
```

`useAsyncData` 组合函数是包装和等待多个 `useFetch` 完成，并获取每个结果的绝佳方式。

```ts
const { data: discounts, pending } = await useAsyncData('cart-discount', async () => {
  const [coupons, offers] = await Promise.all([$fetch('/cart/coupons'), $fetch('/cart/offers')])

  return {
    coupons,
    offers
  }
})
```

### 选项

#### 懒加载

  默认情况下，数据获取的组合函数会在异步函数解析完成之前使用Vue的`Suspense`进行页面导航。通过使用`lazy`选项，可以忽略此功能在客户端导航时的使用。在这种情况下，你需要手动处理加载状态，使用`pending`值。

  使用lazy时，会先渲染静态的内容，等数据返回之后，接着渲染需要数据的内容

**app.vue**

```vue
<script setup lang="ts">
const { pending, data: posts } = useFetch('/api/posts', {
  lazy: true
})
</script>

<template>
  <!-- 你需要处理加载状态 -->
  <div v-if="pending">
    加载中...
  </div>
  <div v-else>
    <div v-for="post in posts">
      <!-- 做一些操作 -->
    </div>
  </div>
</template>
```

  你还可以使用[`useLazyFetch`](https://nuxt.com.cn/docs/api/composables/use-lazy-fetch)和`useLazyAsyncData`作为方便的方法来执行相同的操作。

```ts
const { pending, data: posts } = useLazyFetch('/api/posts')
```

#### 仅在客户端获取数据

默认情况下，数据获取的组合函数会在客户端和服务器环境中执行其异步函数。将`server`选项设置为`false`，只在客户端执行调用。在初始加载时，在水合过程完成之前不会获取数据，因此你需要处理一个加载状态，但在随后的客户端导航中，数据将在加载页面之前等待获取。

与`lazy`选项结合使用，这对于首次渲染不需要的数据（例如，非SEO敏感数据）非常有用。

```ts
/* 此调用在水合之前执行 */
const { article } = await useFetch('api/article')

/* 此调用仅在客户端执行 */
const { pending, data: posts } = useFetch('/api/comments', {
  lazy: true,
  server: false
})
```

`useFetch`组合函数用于在设置方法中调用，或在生命周期钩子函数的函数顶层直接调用，否则你应该使用[`$fetch`方法](https://nuxt.com.cn/docs/getting-started/data-fetching#fetch)。