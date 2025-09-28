# next.js

## 简介

  是一个 React 开发框架，Next.js 具有同类框架中最佳的“开发人员体验”和许多内置功能。列举其中一些如下：

- 直观的、 [基于页面](https://www.nextjs.cn/docs/basic-features/pages) 的路由系统（并支持 [动态路由](https://www.nextjs.cn/docs/routing/dynamic-routes)）
- [预渲染](https://www.nextjs.cn/docs/basic-features/pages#pre-rendering)。支持在页面级的 [静态生成](https://www.nextjs.cn/docs/basic-features/pages#static-generation-recommended) (SSG) 和 [服务器端渲染](https://www.nextjs.cn/docs/basic-features/pages#server-side-rendering) (SSR)
- 自动代码拆分，提升页面加载速度
- 具有经过优化的预取功能的 [客户端路由](https://www.nextjs.cn/docs/routing/introduction#linking-between-pages)
- [内置 CSS](https://www.nextjs.cn/docs/basic-features/built-in-css-support) 和 [Sass 的支持](https://www.nextjs.cn/docs/basic-features/built-in-css-support#sass-support)，并支持任何 [CSS-in-JS](https://www.nextjs.cn/docs/basic-features/built-in-css-support#css-in-js) 库
- 开发环境支持 [快速刷新](https://www.nextjs.cn/docs/basic-features/fast-refresh)
- 利用 Serverless Functions 及 [API 路由](https://www.nextjs.cn/docs/api-routes/introduction) 构建 API 功能
- 完全可扩展

## 路由

  在 Next.js 中，页面是从`page`目录下的文件导出的 React 组件。

  一个页面根据其文件名与路由关联。例如，在开发中：

- `/`路由与`page`文件夹下的`pages/index.js`文件相关联
- `/posts/first-post`路由与`page`文件夹下的``pages/posts/first-post.js`  `这个js文件相关联

### 创建一个页面

  一个页面就是`page`文件夹下的js文件，这个js文件默认导出的内容就是页面所渲染的内容。如：

  在`page`文件夹下创建`first-post.jsx`文件，该文件默认导出下面这个函数：

```react
// first-post.jsx
export default function FirstPost() {
  return <h1>First Post</h1>
}
```

  启动next.js服务，访问`localhost:3000/first-post`，页面所展示的内容就是上面函数默认导出的内容。

## 预渲染和获取数据

  在讨论数据获取之前，我们先来谈谈 Next.js 中最重要的概念之一：预渲染。

  默认情况下，Next.js 会预先渲染每个页面。这意味着 Next.js 会提前为每个页面生成 HTML，而不是全部由客户端 JavaScript 完成。预渲染可以提高性能和搜索引擎优化。

  每个生成的 HTML 都与该页面所需的最少 JavaScript 代码相关联。当浏览器加载页面时，页面的 JavaScript 代码就会运行，使页面具有完全的交互性。(此过程称为**hydration**）。

  禁用浏览器中的 JavaScript（Chrome 浏览器的禁用方法如下），然后...
尝试访问此页面。
你应该会看到，你的应用在没有 JavaScript 的情况下进行了渲染。这是因为 Next.js 已将应用程序预渲染为静态 HTML，因此您无需运行 JavaScript 就能看到应用程序的用户界面。

![Pre-rendering](D:\typora复制的图片\pre-rendering.png)

* `hydration`：react 组件初始化，应用程序开始交互

### 预渲染形式

  Next.js 有两种预渲染形式：静态生成和服务器端渲染。两者的区别在于何时生成页面的 HTML。

* （[**Static Generation**](https://www.nextjs.cn/docs/basic-features/pages#static-generation-recommended)）静态生成是在**构建**时生成 HTML 的预渲染方法。预渲染的 HTML 会在每次请求时重复使用。
* （[**Server-side Rendering**](https://www.nextjs.cn/docs/basic-features/pages#server-side-rendering)）服务器端渲染是在**每次请求时**生成 HTML 的预渲染方法。

**在开发模式下（运行 `npm run dev` 或 `yarn dev` 时），每个页面都会在每次请求时进行预渲染，即使是使用静态生成的页面也不例外。**

  重要的是，Next.js 可以让你选择每个页面使用哪种预渲染形式。您可以创建一个 "混合 "Next.js 应用程序，对大部分页面使用静态生成，对其他页面使用服务器端渲染。

#### 什么时候选择Static Generation和Server-side Rendering

  建议尽可能使用静态生成（带数据和不带数据），因为页面可以一次生成并由 CDN 提供服务，这比每次请求都由服务器渲染页面要快得多。

  将静态生成功能用于多种类型的页面，包括

* 营销页面
* 博客文章
* 电子商务产品列表
* 帮助和文档

  你应该问问自己"我能否在用户提出要求之前预先渲染这个页面？如果答案是肯定的，那么您就应该选择静态生成。

  另一方面，如果不能在用户请求之前预先渲染页面，`Static Generation`就不是一个好主意。也许您的页面显示了经常更新的数据，并且页面内容在每次请求时都会更改。

  在这种情况下，您可以使用服务器端呈现。它会慢一些，但是预先呈现的页面将始终是最新的。或者您可以跳过预呈现，使用客户端 JavaScript 来填充频繁更新的数据。

#### 带数据和不带数据的Static Generation

  Static Generation可以在有数据或没有数据的情况下完成。 到目前为止，我们创建的所有页面都不需要获取外部数据。当应用程序构建用于生产时，这些页面将自动静态生成。

![Static Generation without Data](D:\typora复制的图片\static-generation-without-data.png)

  对于在构建时无需获取外部数据即可生成的页面， 生成应用程序，生成 HTML，无需获取外部数据

  不过，对于某些页面，如果不先获取一些外部数据，可能就无法渲染 HTML。也许您需要访问文件系统、获取外部 API 或在构建时查询数据库。Next.js 开箱即支持这种情况--带数据的静态生成。

![Static Generation with Data](D:\typora复制的图片\static-generation-with-data.png)

#### Static Generation with Data using `getStaticProps`

  在 Next.js 中，导出页面组件时，还可以导出一个名为 getStaticProps 的异步函数。如果这样做，那么

* `getStaticProps` 在生产中的构建时间运行（在`npm run build`时，该函数会获取数据，并返回给页面，生成一个静态的HTML，所以在生产模式下，不会被调用），并且在该函数中，您可以获取外部数据并将其作为·`props`发送到页面。

  ```react
  export default function Home(props) { ... }
  
  export async function getStaticProps() {
    // Get external data from the file system, API, DB, etc.
    const data = ...
  
    // The value of the `props` key will be
    //  passed to the `Home` component
    return {
      props: ...
    }
  }
  ```

  Essentially, [`getStaticProps`](https://www.nextjs.cn/docs/basic-features/data-fetching#getstaticprops-static-generation) allows you to tell Next.js: *“Hey, this page has some data dependencies — so when you pre-render this page at build time, make sure to resolve them first!”*

  `getStaticProps` 只在服务器端运行。它永远不会在客户端运行。它甚至不会包含在浏览器的 JS 捆绑程序中。这意味着您可以编写直接数据库查询等代码，而不会将它们发送到浏览器。

  在开发阶段（npm run dev 或 yarn dev），`getStaticProps` 会在每次请求时运行。
在生产环境中，`getStaticProps` 会在构建时运行。
由于要在构建时运行，因此无法使用只有在请求时才可用的数据，例如查询参数或 HTTP 头信息。

#### 服务端渲染

  如果需要在请求时而不是在构建时获取数据，可以尝试使用服务器端渲染：

![Server-side Rendering](D:\typora复制的图片\server-side-rendering-with-data.png)

  要使用服务器端渲染，需要从页面导出 `getServerSideProps` 而不是 `getStaticProps`。

  使用`getServerSideProps`

```react
export async function getServerSideProps(context) {
  return {
    props: {
      // props for your component
    }
  }
}
```

  由于 `getServerSideProps` 是在请求时调用的，因此其参数（上下文）包含请求的特定参数。

  只有在需要对必须在请求时获取数据的页面进行预渲染时，才应使用 getServerSideProps。由于服务器必须在每次请求时计算结果，而且在没有额外配置的情况下，CDN 无法缓存结果，因此首次字节时间 (TTFB) 会比 getStaticProps 慢。

#### 客户端渲染

  如果不需要对数据进行预渲染，也可以使用以下策略（称为客户端渲染）：

* 静态生成（预渲染）页面中不需要外部数据的部分。
* 当页面加载时，使用 JavaScript 从客户端获取外部数据并填充其余部分。

![Client-side Rendering](D:\typora复制的图片\client-side-rendering.png)

  例如，这种方法对于用户仪表盘页面就非常有效。因为仪表盘是用户专用的私人页面，所以搜索引擎优化并不重要，页面也不需要预先渲染。数据会经常更新，这就需要在请求时获取数据。

#### SWR

  Next.js 团队创建了一个用于获取数据的 React 钩子，名为 SWR。如果您要在客户端获取数据，我们强烈推荐您使用它。它可以处理缓存、重新验证、焦点跟踪、间隔重新获取等功能

  事例：

```react
import useSWR from 'swr'

function Profile() {
  const { data, error } = useSWR('/api/user', fetch)

  if (error) return <div>failed to load</div>
  if (!data) return <div>loading...</div>
  return <div>hello {data.name}!</div>
}
```

## 动态路由

  以 **[** 开头并以 **]** 结尾的页面是动态路由。如：`pages/posts/[id].js`

  对于`pages/posts/[id].js`页面，我们需要从该页面导出一个名为 `getStaticPaths` 的异步函数。在这个函数中，我们需要返回一个 id 可能值的列表。

```react
import Layout from '../../components/layout'

export default function Post() {
  return <Layout>...</Layout>
}

export async function getStaticPaths() {
  // Return a list of possible value for id
}
```

  对于不同的`params`参数如何获取？在`getStaticPaths`函数中可以获取。getStaticProps 的参数包含 id（因为文件名是 `[id].js`）。

```react
import Layout from '../../components/layout'

export default function Post() {
  return <Layout>...</Layout>
}

export async function getStaticPaths() {
  // Return a list of possible value for id
}

export async function getStaticProps({ params }) {
  // Fetch necessary data for the blog post using params.id
}
```

  对于`pages/posts/ssg-ssr`和`pages/posts/pre-rendering`页面有相同的部分，所以可以选择使用动态路由，在`page`文件夹下的`posts`文件夹下创建`[id].js`文件。

  创建`lib/posts.js`文件，添加下面函数（该函数通过 node API 的 fs 模块，读取放在src下的md文件）

```react
// lib/posts.js
export function getAllPostIds() {
  const fileNames = fs.readdirSync(postsDirectory)

  // Returns an array that looks like this:
  // [
  //   {
  //     params: {
  //       id: 'ssg-ssr'
  //     }
  //   },
  //   {
  //     params: {
  //       id: 'pre-rendering'
  //     }
  //   }
  // ]
  return fileNames.map(fileName => {
    return {
      params: {
        id: fileName.replace(/\.md$/, '')
      }
    }
  })
}
```

  我们需要在`pages/posts/[id].js`文件下添加`getStaticPaths`函数，该函数需要返回paths列表，表示匹配的路径。

```react
export async function getStaticPaths() {
  const paths = getAllPostIds()
  return {
    paths,
    fallback: false
  }
}
```

  id（指的是`[id].js`的id值） 的可能值数组必须是返回对象的路径键值。这正是 getAllPostIds() 的返回值。

  如果`fallback`为`false`，访问不在`paths`列表的路径将会导致404