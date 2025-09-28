# github action

## 简介

  GitHub Actions 是一种持续集成和持续交付 (CI/CD) 平台，可用于自动执行生成、测试和部署管道。 您可以创建工作流程来构建和测试存储库的每个拉取请求，或将合并的拉取请求部署到生产环境。

  GitHub Actions 不仅仅是 DevOps，还允许您在存储库中发生其他事件时运行工作流程。 例如，您可以运行工作流程，以便在有人在您的存储库中创建新问题时自动添加相应的标签。

### shell

  使用不同的`shell`。

```yml
jobs:
	run-windows-commands:
		runs-on: windows-lastest
		steps:
			- name: Directory PowerShell
				run: Get-Location
			- name: Directory shell
				run: pwd
				# 使用指定的shell
				shell: bash
```

  默认情况下`windows`使用的是`PowerShell`，我们可以使用`shell`属性，指定其他的shell运行命令（一定要是系统支持的shell）。

### needs

  指定的jobs需要在其他的jobs完成之后再运行

````yml
jobs:
	run-shell-command:
		runs-on: ubuntu-lastest
		step:
			- name: echo a string
				run: echo "hello world"
	run-windows-commands:
		runs-on: windows-lastest
		needs: ['run-shell-command']
		steps:
			- name: Directory PowerShell
				run: Get-Location
			- name: Directory shell
				run: pwd
				# 使用指定的shell
				shell: bash
````

### 输入和输出

  当我们使用别人的`github action`时，我们可以使用`with`和`output`来提供输入的内容和获取输出的内容

```yml
jobs:
	run-js-github-action:
		runs-on: ubuntu-lastest
		steps:
			- name: Simple JS action
			id: greet
			uses: actions/hello-world-javascript-action@v1
			# 向 action 提供变量
			with:
				who-to-greet: soda
			- name: Log Greet Time
			run: echo "${{ steps.greet.outputs.time }}"
```

  获取别人的`github action`的输出时，我们需要一个id，告诉程序指的是哪个`github action`。上面代码中`id: greet`指定id。由于是动态的获取，所以需要使用`${{  }}`来使用变量，通过`${{ steps.greet.outputs }}`获取`id`为greet的actions的输出

### types

  指定触发事件的类型。

```yml
name: action workflow

on: 
	push:
	pull_request:
		types: [closed, assigned, opened, reopened]
jobs:
  # ....
```

  上面代码中，我们指定`pull_request`的类型，当`pull_request`被打开，关闭，重新打开，分配的时候触发这个workflow

### schedule（时间表）

  我们可以设置workflow在特定的时间自动运行，使用`schedule`。

```yml
name: action workflow

on: 
	schedule:
		- cron: "0 1 * * *"
		- cron: "1 1 * * *"
	pull_request:
		types: [closed, assigned, opened, reopened]
jobs:
  # ....
```

  具体的cron表可以看https://help.aliyun.com/zh/ecs/user-guide/cron-expressions，也可以使用https://cron.qqe2.com/修改

  我们可以指定多个`cron`，如上面代码

### 手动触发事件

  `github action`一般都是监听事件触发，如：push、pull_request、schedule。我们可以使用`repository_dispatch`手动触发。

  我们需要发送一个HTTP POST请求到`https://api.github.com/repos/[username]/[repository]/dispatch`，并且需要设置请求头`Accept: application/vnd.github.everest-preview+json`（如果这个请求头不对试试看这个`Accept: application/vnd.github+json`）

```yml
on:
  repository_dispatch
jobs: 
	# ....
```

  默认是不管什么样的POST请求都会执行这个workflow，可以使用 `types` 关键字限制工作流，使其在 `repository_dispatch` Webhook 有效负载中发送特定 `event_type` 值时运行。

```yml
on:
  repository_dispatch:
    types: [test_result]
jobs: 
	# ....
```

  我们发送请求时需要带上body，`event_type`就是触发workflow的类型

```json
{
  "event_type": "test_result",
}
```

  并且我们还可以带上参数，并且在workflow中使用

```json
{
  "event_type": "test_result",
  "client_payload": {
    "passed": false,
    "message": "Error: timeout"
  }
}
```

  通过 `client_payload` 参数发送的任何数据都将在工作流的 `github.event` 上下文中可用。 

```yml
on:
  repository_dispatch:
    types: [test_result]

jobs:
  run_if_failure:
    if: ${{ !github.event.client_payload.passed }}
    runs-on: ubuntu-latest
    steps:
      - env:
          MESSAGE: ${{ github.event.client_payload.message }}
        run: echo $MESSAGE
```

  **注意：**

  访问需要获取权限，你可以去github上获取token。点击头像，点击settings，点击左边最下面的`Developer settings`，点击`Personal access tokens`，选择`Tokens(classic)`，点击Generate a personal access token。

  描述这个token的作用，设置过期时间，选择权限（这里勾选repo），点击`Generate token`，生成token。

### 不同分支触发事件

  触发事件时，我们可以指定触发的分支有哪些，通过`branches`指定。还可以通过`branches-ignore`指定哪些分支忽略这个事件

  **branches和branches-ignore不能一起使用**

```yml
name: learn github action
run-name: test run-name flied
on:
  push:
    branches: [master, dev]
    branches-ignore: [test]
jobs: 
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: checkout
        uses: actions/checkout@v2
      - name: prepare node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: node helloworld.js
```

  我们还可以指定分支以什么为开头的分支才能触发这个事件

  如：`feature/*`、`featyre/**`

```yml
name: learn github action
run-name: test run-name flied
on:
  push:
    branches:
    	- master
    	- 'feature/*'
    	- 'featyre/**'
    	# 排除
    	- '!feature/c'
    # 排除
    branches-ignore: [test]
```

### 指定tags触发事件

  我们可以指定特定的tags触发workflow

  **tags和tags-ignore不能一起使用**

```yml
name: learn github action
run-name: test run-name flied
on:
  push:
    branches:
    	- master
    	- 'feature/*'
    	- 'featyre/**'
    	# 排除
    	- '!feature/c'
    # 指定 tags
    tags:
    	- v1.*
    # 排除特定的 tags
    tags-ignore: - 0.*
```

### 指定特定文件（path）

  **不能同时使用 `paths` 和 `paths-ignore`**，如果至少一个路径与 `paths` 筛选器中的模式匹配，则工作流将运行。 例如，只要推送 JavaScript 文件 (`.js`)，就会运行以下工作流。

```yaml
on:
  push:
    paths:
      - '**.js'
```

### 使用环境变量

  在`github action`中我们可以使用环境变量，可以设置在全局、jobs、steps中

```yml
name: ENV Variables
on: push

env:
  WF_ENV: Avaible in all jobs

jobs:
  log-env:
    runs-on: ubuntu-latest
    env:
      JOB_ENV: Avaible in this job
    steps:
      - name: Log env variables
        env:
          STEP_ENV: Avaible in this step
        run: |
          echo "WF_ENV: ${WF_ENV}"
          echo "JOB_ENV: ${JOB_ENV}"
          echo "STEP_ENV: ${STEP_ENV}"
```

### 默认环境变量

  github action给我们默认设置了一些环境变量

```yml
name: ENV Variables
on: push

env:
  WF_ENV: Avaible in all jobs

jobs:
  log-default-env:
    runs-on: ubuntu-latest
    steps:
      - name: Default ENV Variables
        run: |
        	echo "HOME: ${{ home }}"
          echo "GITHUB_WORKFLOW: ${{ github.workflow }}"
          echo "GITHUB_ACTION: ${{ github.action }}"
          echo "GITHUB_ACTION: ${{ github.actions }}"
          echo "GITHUB_ACTOR: ${{ github.actor }}"
          echo "GITHUB_REPOSITORY: ${{ github.repository }}"
          echo "GITHUB_EVENT_NAME: ${{ github.event_name }}"
          echo "GITHUB_WORKSPACE: ${{ github.workspace }}"
          echo "GITHUB_SHA: ${{ github.sha }}"
          echo "GITHUB_REF: ${{ github.ref }}"
          echo "GITHUB_REPOSITORY_OWNER: ${{ github.repository_owner }}"
```

### 使用加密的环境变量

  对于一些需要保密的环境变量，我们可以配置到我们的github的`Secrets`中。

  点击settings

![存储库标头的屏幕截图，其中显示了选项卡。 “设置”选项卡以深橙色边框突出显示。](D:\typora复制的图片\repo-actions-settings.png)

  找到左边的`Secrets and Variables`，选择`actions`，选择`secrets`，点击`New repository secret`创建新的`secret`

```yml
name: ENV Variables
on: push

env:
  WF_ENV: Avaible in all jobs

jobs:
  log-default-env:
    runs-on: ubuntu-latest
    steps:
      - name: Default ENV Variables
        run: |
        	echo "MY_ENV: ${{ secrets.MY_ENV }}"
```

### 表达式

  你可以使用表达式程序化设置工作流程文件中的环境变量和访问上下文。 表达式可以是文字值、上下文引用或函数的任意组合。 可以使用运算符组合文字、上下文引用和函数。

  表达式通常与工作流文件中的条件 `if` 关键字一起使用，以确定是否应运行步骤。 如果 `if` 条件为 `true`，该步骤将运行。

  您需要使用特定语法指示 GitHub 对表达式求值，而不是将其视为字符串。

#### 文本

  作为表达式的一部分，可使用 `boolean`、`null`、`number` 或 `string` 数据类型。

| 数据类型  | 文本值                                                       |
| :-------- | :----------------------------------------------------------- |
| `boolean` | `true` 或 `false`                                            |
| `null`    | `null`                                                       |
| `number`  | JSON 支持的任何数字格式。                                    |
| `string`  | 无需将字符串括在 `${{` 和 `}}` 中。 但是，如果这样做，则必须在字符串两边使用单引号 (`'`)。 若要使用文本单引号，请使用额外的单引号 (`''`) 转义文本单引号。 用双引号 (`"`) 括起来会引发错误。 |

  请注意，在条件中，假值（`false`、`0`、`-0`、`""`、`''`、`null`）被强制转换为 `false`，且真值（`true` 和其他非假值）被强制转换为 `true`。

  **GitHub 在比较字符串时忽略大小写。**

```yml
env:
  myNull: ${{ null }}
  myBoolean: ${{ false }}
  myIntegerNumber: ${{ 711 }}
  myFloatNumber: ${{ -9.2 }}
  myHexNumber: ${{ 0xff }}
  myExponentialNumber: ${{ -2.99e-2 }}
  myString: Mona the Octocat
  myStringInBraces: ${{ 'It''s open source!' }}
```

#### 运算符

| 运算符 | 说明         |
| :----- | :----------- |
| `( )`  | 逻辑分组     |
| `[ ]`  | 索引         |
| `.`    | 属性取消引用 |
| `!`    | Not          |
| `<`    | 小于         |
| `<=`   | 小于或等于   |
| `>`    | 大于         |
| `>=`   | 大于或等于   |
| `==`   | 等于         |
| `!=`   | 不等于       |
| `&&`   | 且           |
| `||`   | 或           |

- GitHub 在比较字符串时忽略大小写。
- `steps.<step_id>.outputs.<output_name>` 计算为字符串。

  如果类型不匹配，GitHub 强制转换类型为数字。 GitHub 使用这些转换将数据类型转换为数字：

| 类型   | 结果                                                         |
| :----- | :----------------------------------------------------------- |
| Null   | `0`                                                          |
| 布尔   | `true` 返回 `1` `false` 返回 `0`                             |
| String | 从任何合法的 JSON 数字格式进行分析，否则为 `NaN`。 注意：空字符串返回 `0`。 |
| 数组   | `NaN`                                                        |
| 对象   | `NaN`                                                        |

- 一个 `NaN` 与另一个 `NaN` 的比较不会生成 `true`。 有关详细信息，请参阅“[NaN Mozilla 文档](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)”。
- GitHub 在比较字符串时忽略大小写。
- 对象和数组仅在为同一实例时才视为相等。

  GitHub 提供可在表达式中使用的类似三元运算符的行为。 通过以这种方式使用三元运算符，可以根据条件动态设置环境变量的值，而无需为每个可能的选项编写单独的 if-else 块。

```yml
env:
  MY_ENV_VAR: ${{ github.ref == 'refs/heads/main' && 'value_for_main_branch' || 'value_for_other_branches' }}
```

#### 内置函数

##### contains

```
contains( search, item )
```

  如果 `search` 包含 `item`，则返回 `true`。 如果 `search` 是一个数组，`item` 是数组中的一个元素，此函数将返回 `true`。 如果 `search` 是一个字符串，`item` 是 `search` 的 substring，此函数将返回 `true`。 此函数不区分大小写。 抛出值到字符串。

```yml
contains('Hello world', 'llo')
contains(github.event.issue.labels.*.name, 'bug')
contains(fromJSON('["push", "pull_request"]'), github.event_name)
```

##### startWith

```
startsWith( searchString, searchValue )
```

  如果 `searchString` 以 `searchValue` 开头，将返回 `true`。 此函数不区分大小写。 抛出值到字符串。

  `startsWith('Hello world', 'He')` 返回 `true`。

##### endsWith

```
endsWith( searchString, searchValue )
```

  如果 `true` 以 `searchString` 结尾，则返回 `searchValue`。 此函数不区分大小写。 抛出值到字符串。

  `endsWith('Hello world', 'ld')` 返回 `true`。

##### format

```
format( string, replaceValue0, replaceValue1, ..., replaceValueN)
```

  将 `string` 中的`{0}、{1}、{2}...{N}`替换为变量 `replaceValue0, replaceValue1, ..., replaceValueN`。 `string` 中的变量是使用 `{N}` 语法指定的，其中 `N` 是一个整数。 必须至少指定一个 `replaceValue` 和 `string`。 可使用的变量 (`replaceValueN`) 的数量没有上限。 使用双小括号逸出大括号。

```yml
# 返回“Hello Mona the Octocat”。
format('Hello {0} {1} {2}', 'Mona', 'the', 'Octocat')
```

##### join

```
join( array, optionalSeparator )
```

  `array` 的值可以是数组，也可以是字符串。 `array` 中的所有值都连接成一个字符串。 如果提供 `optionalSeparator`（`optionalSeparator`是分隔符）则它将插入到连接的值之间， 否则使用默认分隔符 `,`。 抛出值到字符串。

```yml
join(github.event.issue.labels.*.name, ', ') 
```

##### toJSON

```
toJSON(value)
```

  对 `value` 返回适合打印的 JSON 表示形式（将value转换为JSON并返回）。

  打印上下文时，可以使用

```yml
# 可能会返回 { "status": "success" }
toJSON(job) 
```

##### fromJSON

```
fromJSON(value)
```

  返回 `value` 的 JSON 对象或 JSON 数据类型。 可以使用此函数将 JSON 对象作为计算表达式提供，或使用此函数转换可以 JSON 或 JavaScript 表示的任何数据类型，例如字符串、布尔值、null 值、数组和对象。

此工作流在一个作业中设置 JSON 矩阵，并使用输出和 `fromJSON` 将其传递给下一个作业。

```yaml
name: build
on: push
jobs:
  job1:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set-matrix.outputs.matrix }}
    steps:
      - id: set-matrix
        run: echo "matrix={\"include\":[{\"project\":\"foo\",\"config\":\"Debug\"},{\"project\":\"bar\",\"config\":\"Release\"}]}" >> $GITHUB_OUTPUT
  job2:
    needs: job1
    runs-on: ubuntu-latest
    strategy:
      matrix: ${{ fromJSON(needs.job1.outputs.matrix) }}
    steps:
      - run: build
```

  此工作流使用 `fromJSON` 将环境变量从字符串转换为布尔值或整数。

```yaml
name: print
on: push
env:
  continue: true
  time: 3
jobs:
  job1:
    runs-on: ubuntu-latest
    steps:
      - continue-on-error: ${{ fromJSON(env.continue) }}
        timeout-minutes: ${{ fromJSON(env.time) }}
        run: echo ...
```

  此示例工作流设置环境变量：将 `continue` 设置为布尔值 `true`，将 `time` 设置为整数值 `3`。

  工作流使用 `fromJSON()` 函数将环境变量 `continue` 从字符串转换为布尔值，从而允许其决定是否在出错时继续。 同样，它将 `time` 环境变量从字符串转换为整数，以分钟为单位设置作业的超时值。

##### hashFiles

```
hashFiles(path)
```

  返回与 `path` 模式匹配的文件集的单个哈希。 可以提供用逗号分隔的单个 `path` 模式或多个 `path` 模式。 `path` 与 `GITHUB_WORKSPACE` 目录相关，且仅包含 `GITHUB_WORKSPACE` 内的文件。 此函数为每个匹配的文件计算单独的 SHA-256 哈希， 然后使用这些哈希来计算文件集的最终 SHA-256 哈希。 如果 `path` 模式与任何文件都不匹配，则返回空字符串。 有关 SHA-256 的详细信息，请参阅“[SHA-2](https://en.wikipedia.org/wiki/SHA-2)”。

  您可以使用模式匹配字符来匹配文件名。 与 `hashFiles` 匹配的模式遵循 glob 模式匹配，并且在 Windows 上不区分大小写。 有关支持的模式匹配字符的详细信息，请参阅 `@actions/glob` 文档中的[模式](https://www.npmjs.com/package/@actions/glob#patterns)部分。

  匹配存储库中的任何 `package-lock.json` 文件。

```yml
hashFiles('**/package-lock.json')
```

  为存储库中的任何 `package-lock.json` 和 `Gemfile.lock` 文件创建哈希。

```yml
hashFiles('**/package-lock.json', '**/Gemfile.lock')
```

#### 状态检查函数

  可以将以下状态检查函数用作 `if` 条件中的表达式。 除非包含这些函数之一，否则将应用 `success()` 的默认状态检查。

#### success

  当前面的所有步骤都成功时返回 `true`。

```yml
steps:
  ...
  - name: The job has succeeded
    if: ${{ success() }}
```

#### always

  导致步骤始终执行，并返回 `true`，即使取消也一样。 `always` 表达式最适用于步骤级别或预期即使作业取消仍会运行的任务。 例如，即使作业取消，仍然可以使用 `always` 发送日志。

```yml
steps:
  ...
  - name: send message
    if: ${{ always() }}
```

#### cancelled

    如果工作流被取消，则返回 `true`。

```yml
if: ${{ cancelled() }}
```

#### failure

  jobs的任何先前步骤失败，将返回 `true`。 如果有一系列依赖项jobs，则 `failure()` 在任何上级作业失败时返回 `true`。

```yml
steps:
  ...
  - name: The job has failed
    if: ${{ failure() }}
```

  可以包含一个在失败后运行的步骤的额外条件，但仍必须包含 `failure()` 以覆盖自动应用于不包含状态检查函数的 `if` 条件的默认 `success()` 状态检查。

```yml
steps:
  ...
  - name: Failing step
    id: demo
    run: exit 1
  - name: The demo step has failed
    if: ${{ failure() && steps.demo.conclusion == 'failure' }}
```

#### 对象过滤器

  可使用 `*` 语法来应用筛选器并选择集合中的匹配项。

  例如，考虑名为 `fruits` 的对象数组。

```json
[
  { "name": "apple", "quantity": 1 },
  { "name": "orange", "quantity": 2 },
  { "name": "pear", "quantity": 1 }
]
```

  筛选器 `fruits.*.name` 返回数组 `[ "apple", "orange", "pear" ]`。

  还可以对某个对象使用 `*` 语法。 例如，假设有一个名为 `vegetables` 的对象。

```json
{
  "scallions":
  {
    "colors": ["green", "white", "red"],
    "ediblePortions": ["roots", "stalks"],
  },
  "beets":
  {
    "colors": ["purple", "red", "gold", "white", "pink"],
    "ediblePortions": ["roots", "stems", "leaves"],
  },
  "artichokes":
  {
    "colors": ["green", "purple", "red", "black"],
    "ediblePortions": ["hearts", "stems", "leaves"],
  },
}
```

  筛选器 `vegetables.*.ediblePortions` 的计算结果如下：

```json
[
  ["roots", "stalks"],
  ["hearts", "stems", "leaves"],
  ["roots", "stems", "leaves"],
]
```

  由于对象不保留顺序，因此无法保证输出的顺序。

### github token

  使用 [GitHub API](https://docs.github.com/zh/rest/overview/authenticating-to-the-rest-api) 或[命令行](https://docs.github.com/zh/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#using-a-personal-access-token-on-the-command-line)时，可使用 Personal access token 替代密码向 GitHub 进行身份验证。

  Personal access token 旨在代表你自己访问 GitHub 资源。 若要代表组织访问资源，或为长时间的集成而访问，应使用 GitHub App。

  GitHub 目前支持两种类型的 personal access token：fine-grained personal access token 和 personal access tokens (classic)。 GitHub 建议尽可能使用 fine-grained personal access token 而不是 personal access tokens (classic)。

  所有 fine-grained personal access token 和 personal access tokens (classic) 都与生成它们的用户相关联，如果用户失去对资源的访问权限，则会变为非活动状态。

  组织所有者可以设置策略来限制 personal access tokens (classic) 对其组织的访问。

  使用存储库的 `GITHUB_TOKEN` 执行任务时，`GITHUB_TOKEN` 触发事件，除 `workflow_dispatch` 和 `repository_dispatch` 以外， 将不会创建新的工作流运行。

  可以使用标准语法引用密钥以使用 `GITHUB_TOKEN`：`${{ secrets.GITHUB_TOKEN }}`。 `GITHUB_TOKEN` 的使用示例包括将令牌作为某个操作的输入来传递，或使用它来发出经验证的 GitHub API 请求。

```yml
name: Open new issue
on: workflow_dispatch

jobs:
  open-issue:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: write
    steps:
      - run: |
          gh issue --repo ${{ github.repository }} \
            create --title "Issue title" --body "Issue body"
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

  可以使用 `GITHUB_TOKEN` 进行经过验证的 API 调用。 此示例工作流程使用 GitHub REST API 创建议题：

```yaml
name: Create issue on commit

on: [ push ]

jobs:
  create_issue:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: Create issue using REST API
        run: |
          curl --request POST \
          --url https://api.github.com/repos/${{ github.repository }}/issues \
          --header 'authorization: Bearer ${{ secrets.GITHUB_TOKEN }}' \
          --header 'content-type: application/json' \
          --data '{
            "title": "Automated issue for commit: ${{ github.sha }}",
            "body": "This issue was automatically created by the GitHub Action workflow **${{ github.workflow }}**. \n\n The commit hash was: _${{ github.sha }}_."
            }' \
          --fail
```

### context

  上下文是一种访问工作流运行、变量、运行器环境、作业及步骤相关信息的方式。 每个上下文都是一个包含属性的对象，属性可以是字符串或其他对象。

  在不同的工作流运行条件下，上下文、对象和属性大不相同。 例如，`matrix` 上下文仅针对[矩阵](https://docs.github.com/zh/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymatrix)中的作业填充。

| 上下文名称 | 类型     | 说明                                                         |
| :--------- | :------- | :----------------------------------------------------------- |
| `github`   | `object` | 工作流程运行的相关信息。 有关更多信息，请参阅 [`github` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#github-context)。 |
| `env`      | `object` | 包含工作流、作业或步骤中设置的变量。 有关更多信息，请参阅 [`env` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#env-context)。 |
| `vars`     | `object` | 包含存储库、组织或环境级别设置的变量。 有关更多信息，请参阅 [`vars` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#vars-context)。 |
| `job`      | `object` | 有关当前运行的作业的信息。 有关更多信息，请参阅 [`job` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#job-context)。 |
| `jobs`     | `object` | 仅适用于可重用工作流，包含可重用工作流中的作业输出。 有关更多信息，请参阅 [`jobs` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#jobs-context)。 |
| `steps`    | `object` | 有关当前作业中已运行的步骤的信息。 有关更多信息，请参阅 [`steps` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#steps-context)。 |
| `runner`   | `object` | 有关运行当前作业的运行器的信息。 有关更多信息，请参阅 [`runner` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#runner-context)。 |
| `secrets`  | `object` | 包含可用于工作流运行的机密的名称和值。 有关更多信息，请参阅 [`secrets` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#secrets-context)。 |
| `strategy` | `object` | 有关当前作业的矩阵执行策略的信息。 有关更多信息，请参阅 [`strategy` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#strategy-context)。 |
| `matrix`   | `object` | 包含在工作流中定义的应用于当前作业的矩阵属性。 有关更多信息，请参阅 [`matrix` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#matrix-context)。 |
| `needs`    | `object` | 包含定义为当前作业依赖项的所有作业的输出。 有关更多信息，请参阅 [`needs` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#needs-context)。 |
| `inputs`   | `object` | 包含可重用或手动触发的工作流的输入。 有关更多信息，请参阅 [`inputs` 上下文](https://docs.github.com/zh/actions/learn-github-actions/contexts#inputs-context)。 |

- 索引语法：`github['sha']`
- 属性取消引用语法：`github.sha`

  若要使用属性取消引用语法，属性名称必须以字母或 `_` 开头，并且只能包含字母数字字符、`-` 或 `_`。

  如果尝试取消引用不存在的属性，则计算结果为空字符串。

示例：

```yaml
name: CI
on: push
jobs:
  prod-check:
    if: ${{ github.ref == 'refs/heads/main' }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to production server on branch $GITHUB_REF"
```

  此示例中，`if` 语句检查 [`github.ref`](https://docs.github.com/zh/actions/learn-github-actions/contexts#github-context) 上下文以确定当前分支名称；如果名称为 `refs/heads/main`，则执行后续步骤。 `if` 检查由 GitHub Actions 处理，作业仅在结果为 `true` 时才发送到运行器。 将作业发送到运行器后，将执行该步骤，并引用运行器中的 [`$GITHUB_REF`](https://docs.github.com/zh/actions/learn-github-actions/variables#default-environment-variables) 变量。

下表列出了工作流程中每一个上下文和特殊函数可以使用的地方。 除非下面列出，否则可以在任何地方使用函数。

| 工作流程键                                         | 上下文                                                       | 特殊函数                                         |
| :------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------- |
| `run-name`                                         | `github, inputs, vars`                                       | 无                                               |
| `env`                                              | `github, secrets, inputs, vars`                              | 无                                               |
| `jobs.<job_id>.concurrency`                        | `github, needs, strategy, matrix, inputs, vars`              | 无                                               |
| `jobs.<job_id>.container`                          | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.container.credentials`              | `github, needs, strategy, matrix, env, vars, secrets, inputs` | 无                                               |
| `jobs.<job_id>.container.env.<env_id>`             | `github, needs, strategy, matrix, job, runner, env, vars, secrets, inputs` | 无                                               |
| `jobs.<job_id>.container.image`                    | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.continue-on-error`                  | `github, needs, strategy, vars, matrix, inputs`              | 无                                               |
| `jobs.<job_id>.defaults.run`                       | `github, needs, strategy, matrix, env, vars, inputs`         | 无                                               |
| `jobs.<job_id>.env`                                | `github, needs, strategy, matrix, vars, secrets, inputs`     | 无                                               |
| `jobs.<job_id>.environment`                        | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.environment.url`                    | `github, needs, strategy, matrix, job, runner, env, vars, steps, inputs` | 无                                               |
| `jobs.<job_id>.if`                                 | `github, needs, vars, inputs`                                | `always, cancelled, success, failure`            |
| `jobs.<job_id>.name`                               | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.outputs.<output_id>`                | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | 无                                               |
| `jobs.<job_id>.runs-on`                            | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.secrets.<secrets_id>`               | `github, needs, strategy, matrix, secrets, inputs, vars`     | 无                                               |
| `jobs.<job_id>.services`                           | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.services.<service_id>.credentials`  | `github, needs, strategy, matrix, env, vars, secrets, inputs` | 无                                               |
| `jobs.<job_id>.services.<service_id>.env.<env_id>` | `github, needs, strategy, matrix, job, runner, env, vars, secrets, inputs` | 无                                               |
| `jobs.<job_id>.steps.continue-on-error`            | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.env`                          | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.if`                           | `github, needs, strategy, matrix, job, runner, env, vars, steps, inputs` | `always, cancelled, success, failure, hashFiles` |
| `jobs.<job_id>.steps.name`                         | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.run`                          | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.timeout-minutes`              | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.with`                         | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.steps.working-directory`            | `github, needs, strategy, matrix, job, runner, env, vars, secrets, steps, inputs` | `hashFiles`                                      |
| `jobs.<job_id>.strategy`                           | `github, needs, vars, inputs`                                | 无                                               |
| `jobs.<job_id>.timeout-minutes`                    | `github, needs, strategy, matrix, vars, inputs`              | 无                                               |
| `jobs.<job_id>.with.<with_id>`                     | `github, needs, strategy, matrix, inputs, vars`              | 无                                               |
| `on.workflow_call.inputs.<inputs_id>.default`      | `github, inputs, vars`                                       | 无                                               |
| `on.workflow_call.outputs.<output_id>.value`       | `github, jobs, vars, inputs`                                 | 无                                               |

#### 打印上下文信息

  您可以将上下文的内容打印到日志中进行调试。 需要使用 [`toJSON` 函数 ](https://docs.github.com/zh/actions/learn-github-actions/expressions#tojson)才能将 JSON 对象优质打印到日志。

**警告：** 使用整个 `github` 上下文时，请注意其中包含敏感信息，例如 `github.token`。 GitHub 在打印到控制台时会隐藏密钥，但您在导出或打印上下文时应谨慎行事。

YAML

```yaml
name: Context testing
on: push

jobs:
  dump_contexts_to_log:
    runs-on: ubuntu-latest
    steps:
      - name: Dump GitHub context
        env:
          GITHUB_CONTEXT: ${{ toJson(github) }}
        run: echo "$GITHUB_CONTEXT"
      - name: Dump job context
        env:
          JOB_CONTEXT: ${{ toJson(job) }}
        run: echo "$JOB_CONTEXT"
      - name: Dump steps context
        env:
          STEPS_CONTEXT: ${{ toJson(steps) }}
        run: echo "$STEPS_CONTEXT"
      - name: Dump runner context
        env:
          RUNNER_CONTEXT: ${{ toJson(runner) }}
        run: echo "$RUNNER_CONTEXT"
      - name: Dump strategy context
        env:
          STRATEGY_CONTEXT: ${{ toJson(strategy) }}
        run: echo "$STRATEGY_CONTEXT"
      - name: Dump matrix context
        env:
          MATRIX_CONTEXT: ${{ toJson(matrix) }}
        run: echo "$MATRIX_CONTEXT"
```

github context 具体查找https://docs.github.com/zh/actions/learn-github-actions/contexts

### 跳过steps错误

  当 steps 出现错误时，jobs也会出错，可以使用`continue-on-error`防止步骤失败时jobs也会失败。 设置为 `true` 以允许在此步骤失败时作业能够通过。

```yaml
steps:
	- name: echo a string
		run: echo "hello world"
		continue-on-error: true
```

  jobs上也有`continue-on-error`属性，防止workflow运行在jobs失败时失败。 设置为 `true` 以允许工作流运行在此作业失败时通过。

```yaml
jobs:
	run-shell-command:
    runs-on: ubuntu-latest
    continue-on-error: true
    steps:
      - name: checkout
        uses: actions/checkout@v2
      - name: prepare node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: node helloworld.js
```

### 设置超时时间

  设置我们的`steps`和`jobs`运行时间过长时取消这个workflow

```yml
jobs:
	run-shell-command:
    runs-on: ubuntu-latest
    # 自动取消运行之前可让作业运行的最大分钟数。 默认值：360
    timeout-minutes: 2
    steps:
      - name: checkout
        uses: actions/checkout@v2
      - name: prepare node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: node helloworld.js
      	timeout-minutes: 2
```

### 策略模式

#### matrix

  使用 `jobs.<job_id>.strategy.matrix` 定义不同作业配置的矩阵。 在矩阵中，定义一个或多个变量，后跟一个值数组。 例如，以下矩阵有一个称为 `version` 的变量，其值为 `[10, 12, 14]` ，以及一个称为 `os` 的变量，其值为 `[ubuntu-latest, windows-latest]`：

```yaml
jobs:
  example_matrix:
    strategy:
      matrix:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

将针对变量的每个可能组合运行作业。 在此示例中，工作流将运行六个作业，其中一个作业用于每个 `os` 和 `version` 变量组合。

默认情况下，GitHub 将根据运行器的可用性最大程度地增加并行运行的作业数量。 矩阵中变量的顺序决定了作业的创建顺序。 定义的第一个变量将是在工作流运行中创建的第一个作业。 例如，上述矩阵将按以下顺序创建作业：

- `{version: 10, os: ubuntu-latest}`
- `{version: 10, os: windows-latest}`
- `{version: 12, os: ubuntu-latest}`
- `{version: 12, os: windows-latest}`
- `{version: 14, os: ubuntu-latest}`
- `{version: 14, os: windows-latest}`

  矩阵在每次工作流运行时最多将生成 256 个作业。 此限制适用于 GitHub 托管和自托管运行器。

  定义的变量将成为 `matrix` 上下文中的属性，你可以在工作流文件的其他区域中引用该属性。 在此示例中，可以使用 `matrix.version` 和 `matrix.os` 来访问作业正在使用的 `version` 和 `os` 的当前值。 有关详细信息。

```yml
jobs:
  example_matrix:
    strategy:
      matrix:
        os: [ubuntu-22.04, ubuntu-20.04]
        version: [10, 12, 14]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.version }}
```

  作流将运行六个作业，其中针对每个 `os` 和 `version` 变量组合提供一个作业。 每个作业都会将 `runs-on` 值设置为当前的 `os` 值，并将当前的 `version` 值传递给 `actions/setup-node` 操作。

#### matrix.include

  `matrix.include` 扩展现有矩阵配置或添加新配置。 `include` 值是一个对象列表。

  对于 `include` 列表中的每个对象，如果对象中的键:值对均未覆盖任何原始矩阵值，则会将键:值对添加到每个矩阵组合中。 如果对象不能添加到任何矩阵组合中，将改为创建新的矩阵组合。 请注意，不会覆盖原始矩阵值，但可以覆盖添加的矩阵值。

  例如，此矩阵：

```yaml
strategy:
  matrix:
    fruit: [apple, pear]
    animal: [cat, dog]
    include:
      - color: green
      - color: pink
        animal: cat
      - fruit: apple
        shape: circle
      - fruit: banana
      - fruit: banana
        animal: cat
```

将生成具有以下矩阵组合的六个作业：

- `{fruit: apple, animal: cat, color: pink, shape: circle}`
- `{fruit: apple, animal: dog, color: green, shape: circle}`
- `{fruit: pear, animal: cat, color: pink}`
- `{fruit: pear, animal: dog, color: green}`
- `{fruit: banana}`
- `{fruit: banana, animal: cat}`

遵循以下逻辑：

- `{color: green}` 添加到所有原始矩阵组合，因为它可以添加，而不会覆盖原始组合的任何部分。
- `{color: pink, animal: cat}` 仅将 `color:pink` 添加到包含 `animal: cat` 的原始矩阵组合中。 这会覆盖上一个 `include` 条目添加的 `color: green`。
- `{fruit: apple, shape: circle}` 仅将 `shape: circle` 添加到包含 `fruit: apple` 的原始矩阵组合中。
- `{fruit: banana}` 添加到任何原始矩阵组合时都会覆盖值，因此会将其作为其他矩阵组合进行添加。
- `{fruit: banana, animal: cat}` 添加到任何原始矩阵组合时都会覆盖值，因此会将其作为其他矩阵组合进行添加。 它不会添加到 `{fruit: banana}` 矩阵组合中，因为该组合不是原始矩阵组合之一。

#### matrix.exclude

  若要移除矩阵中定义的特定配置，请使用 `jobs.<job_id>.strategy.matrix.exclude`。 排除的配置必须是部分匹配项，才能将其排除。 例如，以下工作流将运行 9 个作业：每 12 个配置一个作业，再减去一个与 `{os: macos-latest, version: 12, environment: production}` 匹配的排除作业，以及两个与 `{os: windows-latest, version: 16}` 匹配的排除作业。

```yaml
strategy:
  matrix:
    os: [macos-latest, windows-latest]
    version: [12, 14, 16]
    environment: [staging, production]
    exclude:
      - os: macos-latest
        version: 12
        environment: production
      - os: windows-latest
        version: 16
runs-on: ${{ matrix.os }}
```

  注意：所有 `include` 组合会在 `exclude` 之后处理。 这允许你使用 `include` 添加回以前排除的组合。

### fail-fast

  `fail-fast`为true时，当一个jobs出错时，停止其他jobs停止运行， `fail-fast`默认为true

  以下工作流将启动四个jobs。 对于每个job，`continue-on-error` 都由 `matrix.experimental` 的值确定。 如果任何具有 `continue-on-error: false` 的作业失败，所有正在进行或加入队列的作业都将被取消。 如果具有 `continue-on-error: true` 的作业失败，则其他作业将不会受到影响。

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    continue-on-error: ${{ matrix.experimental }}
    strategy:
      fail-fast: true
      matrix:
        version: [6, 7, 8]
        experimental: [false]
        include:
          - version: 9
            experimental: true
```

#### max-parallel

  设置同时运行的最大作业数。默认情况下，GitHub 将根据运行器的可用性将并行运行的作业数最大化。

例如，以下工作流一次最多运行两个作业，即使运行器可同时运行六个作业。

```yaml
jobs:
  example_matrix:
    strategy:
      max-parallel: 2
      matrix:
        version: [10, 12, 14]
        os: [ubuntu-latest, windows-latest]
```

### 使用docker

  使用 `jobs.<job_id>.container` 创建用于运行作业中尚未指定容器的任何步骤的容器。 如有步骤同时使用脚本和容器操作，则容器操作将运行为同一网络上使用相同卷挂载的同级容器。

  若不设置 `container`，所有步骤将直接在 `runs-on` 指定的主机上运行，除非步骤引用已配置为在容器中运行的操作。

**注意：**如果工作流使用 Docker 容器操作、作业容器或服务容器，则必须使用 Linux 运行器：

- 如果您要使用 GitHub 托管的运行器，则必须使用 Ubuntu 运行器。
- 如果您要使用自托管运行器，则必须使用 Linux 机器作为运行器，并且必须安装 Docker。
- 用于容器中的 `run` 步骤的默认 shell 是 `sh`，而不是 `bash`。 这可以使用 [`jobs..defaults.run`](https://docs.github.com/zh/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_iddefaultsrun) 或 [`jobs..steps[*\].shell`](https://docs.github.com/zh/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsshell) 进行替代。

### 创建自己的action

  在`.github`文件夹下添加`action`文件夹，action文件夹下添加自定义的文件夹如：`hello`，添加`action.yml`文件到`hello`文件中

```yaml
name: Hello World
author: soda
description: some description
inputs:
  who-to-greet:
  	description: 'who to greet'
  	required: true
  	default: soda
outputs:
	time:
		description: 'The greet time'
runs:
	using: 'node18'
	main: 'index.js'	
```

  添加hello.js文件到hello文件夹中，此时需要安装两个包

```pnpm
pnpm add @action/core @action/github -D
```

  到`hello.js`中引入，并使用

```js
const core = require('@action/core')
const github = require('@action/github')

const name = core.getInput('who-to-greet')
console.log(name)

const time = new Date()
core.setOutput('time', time.toTimeString())
```

  其他workflow使用这个自定义action

```yaml
name: Test Custom action
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    	- uses: actions/check
    	- uses: ./.github/actions/hello
    		id: hello
    		with:
    			who-to-greet: "world"
    	- run: |
    			echo "time: ${{ steps.hello.outputs.time }}"
```



## 基本概念

  GitHub Actions 有一些自己的术语。

（1）**workflow** （工作流程）：持续集成一次运行的过程，就是一个 workflow。

（2）**job** （任务）：一个 workflow 由一个或多个 jobs 构成，含义是一次持续集成的运行，可以完成多个任务。

（3）**step**（步骤）：每个 job 由多个 step 构成，一步步完成。

（4）**action** （动作）：每个 step 可以依次执行一个或多个命令（action）。

### 工作流

  工作流程是一个可配置的自动化过程，它将运行一个或多个作业。 工作流程由签入到存储库的 YAML 文件定义，并在存储库中的事件触发时运行，也可以手动触发，或按定义的时间表触发。

  工作流程在存储库的 `.github/workflows` 目录中定义，存储库可以有多个工作流程，每个工作流程都可以执行不同的任务集。 例如，您可以有一个工作流程来构建和测试拉取请求，另一个工作流程用于在每次创建发布时部署应用程序，还有一个工作流程在每次有人打开新议题时添加标签。

## 创建workflow

  在github项目中，找到action按钮

![img](D:\typora复制的图片\bg2019091106.jpg)

  进入action页面后，点击`set up a workflow yourself`

  之后编写一个简单的`workflow`文件即可

```yml
# workflow 名字
name: main
# 触发事件
on: push
# 任务
jobs: 
  # 任务名字
  build-and-test:
  # 运行在哪个系统
    runs-on: ubuntu-latest
    # 任务步骤
    steps:
    # 检查代码
      - name: checkout
        uses: actions/checkout@v2
      # 使用 node
      - name: prepare node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      # 运行 node 命令
      - run: node helloworld.js
```

  点击右侧`commit changes`绿色按钮，选择这个`workflow`的名字，描述信息。直接在主分支上提交这个`workflow`还是新创建一个分支，并且生成一个`pull request`。

  生成的`workflow`需要合并到主分支，本地的主分支需要使用`git pull`拉取最新的请求。拉取最新的请求会看到在项目的根目录会有一个`.github`文件，该文件夹下有一个`workflows`文件夹，文件夹下保存着我们刚刚编写的`workflow`文件。

### workflow 文件

* **`name`**

  `name`字段是 workflow 的名称。如果省略该字段，默认为当前 workflow 的文件名。

  ```bash
  name: GitHub Actions Demo
  ```

* `run-name`：workflow 运行时的名字

* `on`

  `on`字段指定触发 workflow 的条件，通常是某些事件。

  ```bash
  on: push
  ```

  上面代码指定，`push`事件触发 workflow。

  * `push`：`push`事件触发 workflow
  * `create`：创建远程分支时触发 workflow
  * `pull_request`：创建pull request时触发 workflow
  * `delete`：删除远程分支时触发 workflow

* `on`字段也可以是事件的数组。

  ```bash
  on: [push, pull_request]
  ```

  上面代码指定，`push`事件或`pull_request`事件都可以触发 workflow。

* `on.<push|pull_request>.<tags|branches>`

    指定触发事件时，可以限定分支或标签。

  ```yml
  on:
    push:
      branches:    
        - master
  ```

    上面代码指定，只有`master`分支发生`push`事件时，才会触发 workflow。



## 