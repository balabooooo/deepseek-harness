# DeepSeek Harness 学习教程（面向 AI 算法工程师）

> 本教程写给懂模型、懂算法，但不熟悉软件工程开发的读者。目标：读完之后，你能说清 DeepSeek Harness（以下简称 dsh）的架构与各模块的作用，并能动手写出自己的第一个插件。
>
> 内容基于仓库提交 `9e7a0955`（发布版 `0.3.0-rc.4`）。标注“已实测”的命令和输出是我在真实环境中运行得到的；标注“引自官方文档”的内容来自仓库文档，未逐一运行。项目仍在快速迭代，细节可能变化，以仓库文档为准。

## 目录

- [第 0 章 预备知识：给算法工程师的软件概念补课](#第-0-章-预备知识给算法工程师的软件概念补课)
- [第 1 章 DeepSeek Harness 是什么](#第-1-章-deepseek-harness-是什么)
- [第 2 章 快速上手](#第-2-章-快速上手)
- [第 3 章 整体架构](#第-3-章-整体架构)
- [第 4 章 模块地图：各目录与包的作用](#第-4-章-模块地图各目录与包的作用)
- [第 5 章 插件开发实战](#第-5-章-插件开发实战)
- [第 6 章 进阶话题](#第-6-章-进阶话题)
- [附录](#附录)

建议阅读路线：第 0 章按需选读；第 1～4 章通读一遍建立全局认识；第 5 章边读边动手；第 6 章与附录在需要时查阅。

---

## 第 0 章 预备知识：给算法工程师的软件概念补课

本章只讲读懂后文所需的软件概念，并用 Python 生态做类比。

### 0.1 程序、进程与 Node.js

你平时运行 `python train.py` 时，操作系统启动一个**进程**，这个进程加载 Python 解释器，再逐行执行你的脚本。Node.js 是同一类东西，只是它运行的编程语言是 JavaScript 而不是 Python：

| Python 生态 | dsh 所处的 JavaScript 生态 | 说明 |
|---|---|---|
| Python 解释器 | Node.js 运行时 | 都负责执行代码；Node.js 额外自带了文件读写、网络等能力，所以能用来写服务器程序 |
| `python3.12` | `node v24.x` | 版本号要满足项目要求，dsh 要求 `^24.22.3` 或 `>=26.13.1` |
| pip | pnpm | 包管理器 |
| `requirements.txt` | `package.json` | 声明项目依赖哪些包 |
| `venv` 虚拟环境 | `node_modules/` 目录 | 依赖实际安装的位置 |
| PyPI | npm registry | 公共的包仓库 |
| `.py` 源文件 | `.ts` 源文件 | dsh 使用 TypeScript |
| 单入口脚本 | 一个包可以导出多个“入口” | 后文会用 `@deepseek-ai/dsh-tools` 这类名字直接引用某个包 |

### 0.2 TypeScript 速览：只需认得这几种写法

TypeScript = JavaScript + 类型标注。类型只在“编译检查”阶段起作用，运行时会被完全擦除，所以它很像 Python 的类型提示（type hints），但检查更严格。下面是读 dsh 代码时必然遇到的几种写法，每条都给出 Python 对照。

**变量与函数**

```ts
const count: number = 3            // Python: count: int = 3
let name = 'dsh'                   // 类型可以省略，编译器自动推断

function greet(who: string): string {   // 参数类型、返回值类型
  return `Hello, ${who}!`          // 反引号字符串可插值，相当于 f-string
}

const add = (a: number, b: number) => a + b   // 箭头函数，相当于 lambda
```

**异步与 `await`**。JavaScript 的很多操作（网络请求、读写文件、调用模型 API）都是异步的，这一点和 Python 的 `asyncio` 几乎一样：

```ts
async function run() {
  const result = await callModel()   // await 等待一个 Promise（相当于 Python 的 await 一个协程）
  console.log(result)
}
```

`async function*` 与 `yield` 对应 Python 的异步生成器 `async def ... yield`，dsh 用它来表示模型的流式输出。

**模块与导入导出**

```ts
import { defineTool } from '@deepseek-ai/dsh-tools'   // 导入一个包里的函数
import type { Context } from '@deepseek-ai/cordis'    // 只导入类型，运行时不存在
export function apply(ctx: Context) {}                // export 把函数暴露给其他文件使用
```

`import type` 值得单独记住：它只带来编译期的类型信息，**运行时不会去加载那个包**。第 5 章的插件文件只写 `import type { Context }`，因此不产生任何运行时依赖。

**接口（interface）与“声明合并”**

```ts
interface Config {
  greeting: string
  maxRetries: number
}
```

`interface` 描述一个对象应该有哪些字段。dsh 大量使用一种叫**声明合并**的 TypeScript 特性：一个包可以向一个已存在的接口“追加”字段。例如 Cordis 框架定义了 `Context` 接口，工具包通过下面的写法声明“Context 上有一个 `tools` 属性”：

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    tools: ToolsService
  }
}
```

这段代码不生成任何运行时逻辑，只负责让 `ctx.tools` 能通过类型检查。运行时真正把服务挂到 `ctx` 上的，是服务的提供方（见 3.3 节）。

**类（class）与继承**

```ts
class GreeterService extends Service {
  constructor(ctx: Context) {       // 构造函数
    super(ctx, 'greeter')            // 调用父类构造函数
  }
  greet(who: string) { return `Hello, ${who}!` }
}
```

与 Python 的 `class Greeter(Service): def __init__(self, ctx): super().__init__(ctx, 'greeter')` 含义相同。

### 0.3 包与包管理器：npm 与 pnpm

- **包（package）**：一段可复用的代码，有一个全局唯一的名字。dsh 的所有包都以 `@deepseek-ai/dsh-` 开头，例如 `@deepseek-ai/dsh-tools`。`@deepseek-ai/` 叫做作用域（scope），类似 GitHub 的组织名。
- **`package.json`**：每个包的“身份证”，记录名字、版本、入口文件，以及它依赖哪些其他包。其中 `dependencies` 是运行时必需的依赖，`devDependencies` 是只在开发和测试时需要的依赖，`peerDependencies`（对等依赖）表示“我需要这个包，但请使用宿主已经装好的那一份，不要另装一份”。
- **monorepo（单仓库多包）**：把很多相关包放在同一个 Git 仓库里管理。dsh 就是一个 monorepo，`packages/` 下有几十个目录，每个目录是一个独立的包。
- **pnpm**：包管理器，负责按 `package.json` 下载依赖到 `node_modules/`。运行 `pnpm install` 相当于 `pip install -r requirements.txt`。

另外两个常见名词：**CLI**（命令行界面）指在终端里输入的命令；**SDK**（软件开发工具包）指给程序员调用的一组接口，dsh 提供了 TypeScript 和 Python 两种 SDK。

### 0.4 YAML 与 JSON 配置文件

dsh 使用 YAML 文件来描述“启动时要加载哪些插件”。YAML 与 JSON 表达能力相同，但靠缩进表示层级，更易读：

```yaml
# 一个 YAML 列表，包含两个配置项（每一项是一个 Cordis 配置项）
- id: greeter              # 稳定的标识
  name: './greeter.ts'     # 插件文件路径
- id: consumer
  name: './consumer.ts'
  config:                  # 传给插件的配置
    greeting: 'Hi'
```

注意两点：YAML 中 `#` 开头是注释；缩进必须用空格。YAML 还支持一个特殊写法 `!!js`，表示“这个值在加载时用一段 JavaScript 表达式计算”，例如 `!!js process.env.MY_KEY` 表示读取环境变量。

### 0.5 插件架构与依赖注入

这是理解 dsh 最关键的一个概念。

一个传统程序的各个模块通常直接互相调用：A 模块 `import` B 模块，然后调用它。这导致 A 与 B 紧紧绑定，想替换 B 就必须修改 A。

**插件架构**换了一种做法：存在一个“容器”，各个插件不直接互相引用，而是向容器**注册**自己提供的能力，或者声明自己**需要**哪些能力，由容器负责在合适的时机把它们连接起来。这就是**依赖注入**：一个组件需要的依赖不是自己创建的，而是由外部“注入”进来的。

下面用一个类比说明：

```mermaid
flowchart LR
  subgraph TRAD["传统写法：直接引用"]
    A1["模块 A"] -->|直接 import| B1["模块 B"]
  end
  subgraph PLUGIN["插件写法：通过容器连接"]
    A2["插件 A<br/>声明：我需要 tools"] --> C["容器 Context<br/>负责按依赖关系装配"]
    B2["插件 B<br/>注册：我提供 tools"] --> C
  end
```

如果你用过 PyTorch 的模块注册机制或 Flask 的扩展，会发现思路相似：框架留出“挂载点”，功能以插件形式挂上去。

dsh 把这个思路推到了极致：**连 agent 循环本身、模型调用、工具注册表、会话存储，全都是插件**。这就是它自我描述的“一切皆插件（everything is a plugin）”。

---

## 第 1 章 DeepSeek Harness 是什么

### 1.1 从“调用模型 API”到“agent harness”

你大概写过这样的代码：向模型 API 发一段 prompt，拿回一段文本。模型的本质工作只有这一件：**接收一段上下文，生成一段输出**。

但要让模型完成“帮我修好这个仓库里失败的测试”这样的任务，光有模型远远不够。还需要有人负责：

1. 把任务和仓库说明整理成 prompt 发给模型；
2. 读懂模型返回的“我想调用 `read` 工具读取某文件”，真的去读文件；
3. 把文件内容作为工具结果再发给模型；
4. 重复以上过程，直到模型认为任务完成；
5. 把整个过程记录下来，以便中断后恢复；
6. 在模型想执行危险命令时向用户请求确认。

承担这些工作的软件就叫 **agent harness（智能体框架）**。模型是“大脑”，harness 是“身体、工作台和记忆”。

```mermaid
flowchart LR
  subgraph BRAIN["模型负责的部分"]
    GEN["根据上下文生成输出<br/>决定下一步做什么<br/>决定调用哪个工具"]
  end
  subgraph BODY["agent harness 负责的部分"]
    P["组装提示词与上下文"]
    T["执行工具：读文件、跑命令、搜索网页"]
    L["循环：模型 → 工具 → 模型 ……"]
    M["会话日志：记录一切，可恢复"]
    S["安全：沙箱与权限审批"]
  end
  P --> GEN
  GEN --> T
  T --> P
  GEN --> M
  T --> S
```

DeepSeek Harness 是 DeepSeek AI 开源的 agent harness，使用 TypeScript 编写，既能作为带界面的产品使用，也能作为库进行二次开发。

### 1.2 核心理念：一切皆插件

dsh 构建在一个叫 **Cordis** 的插件框架之上。Cordis 提供三样东西（第 3 章会详细讲）：

- **Context（上下文）**：所有插件共享的一个对象，写作 `ctx`，相当于一个“服务目录”。
- **服务（service）**：挂在 `ctx` 上的具名能力，例如 `ctx.tools`（工具注册表）、`ctx.llm`（模型调用）、`ctx.sessions`（会话存储）。
- **事件（event）**：插件之间发布与订阅的消息。

dsh 没有一个“不可改动的内核”。agent 循环、工具、模型适配器、会话日志都是插件，因此任何一部分都可以在配置文件里被替换掉。

### 1.3 运行形态

同一个 dsh，可以通过不同的 **profile**（可以理解为“启动方案”）以多种形态运行：

| 形态 | 命令 | 用途 |
|---|---|---|
| Web UI | `dsh web` | 在浏览器里使用的图形界面，默认地址 `http://127.0.0.1:3080` |
| 桌面应用 | Desktop 安装包 | Electron 桌面版，内嵌同一个 dsh 运行时 |
| 无头模式 | `dsh --profile headless "任务"` | 命令行一次性执行任务，适合脚本 |
| TypeScript / Python SDK | `dsh --profile sdk` | 在你自己的程序里调用 agent |
| ACP | `dsh --profile acp` | 面向自动化工具的 Agent Client Protocol 协议服务 |

这些形态的区别只在于“叠加了哪些插件”，核心是同一套。

---

## 第 2 章 快速上手

### 2.1 安装与启动

**方式一：直接运行发布版（最简单）**。安装 Node.js 24.22.3 或更新的 24.x 版本，然后：

```sh
npx @deepseek-ai/dsh web
```

`npx` 会自动下载并运行 `@deepseek-ai/dsh` 这个包，启动 Web UI 并在浏览器中打开。

**方式二：从源码运行（适合要改代码或开发插件的人）**：

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install        # 安装依赖
pnpm run build      # 构建产物
pnpm dsh web        # 使用已构建的产物启动
```

`pnpm dsh <任意参数>` 表示在源码仓库里运行 dsh 命令。注意 `pnpm run build` 比较消耗内存，官方文档记录其峰值在 8 GB 以上。

### 2.2 第一次对话

启动后，按以下三步操作：

1. **配置模型**：打开 **Settings → Models**，填入 DeepSeek API Key 并保存。密钥保存后立即生效，无需重启。也可以在同一页面添加第三方模型提供商，或通过 **Custom model API** 接入任何兼容 OpenAI、Anthropic、Gemini 协议的自定义端点。
2. **选择工作区**：点击 **Choose workspace**，添加并选择你让 agent 工作的项目目录。未选择工作区时无法发送消息。
3. **发送任务**：新建会话，发送例如“总结这个仓库并指出它的主要包”。agent 可以读写工作区文件、运行命令、委派任务和维护计划；遇到需要审批的操作时界面会先询问你。

启动时大致发生了这些事：

```mermaid
sequenceDiagram
  participant U as 用户
  participant CLI as dsh 命令
  participant BOOT as 启动器
  participant CORDIS as Cordis 容器
  participant WEB as Web 服务
  U->>CLI: dsh web
  CLI->>BOOT: 选择 profile：web
  BOOT->>BOOT: 依次叠加各层 patch 文件
  BOOT->>CORDIS: 按 cordis.yml 装配插件
  CORDIS->>WEB: 各插件按依赖关系就绪
  WEB-->>U: 打印访问地址
  U->>WEB: 浏览器打开界面
```

### 2.3 实测：加载第一个本地插件

这是官方入门教程的第一步，我在真实环境中运行通过（已实测）。

新建文件 `scratch-plugin/src/my-plugin.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] plugin loaded!')
}
```

新建覆盖层文件 `scratch-plugin/cordis.yml`（注意 `name` 必须是**绝对路径**）：

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/my-plugin.ts'
```

启动：

```sh
dsh web --patch ./scratch-plugin/cordis.yml
```

实际输出：

```text
[hello-plugin] plugin loaded!
dsh web: http://127.0.0.1:3080/?token=……
```

第一行来自我们写的插件，说明它确实被加载并执行了；第二行是 Web UI 的访问地址。

### 2.4 安全须知

agent 会真实地读写文件、运行命令，因此使用前需要了解它的安全边界：

- **默认权限策略**：`dsh-base` 把文件写入限制在工作区内，遇到有风险的操作会先向用户请求确认。
- **沙箱**：进程在沙箱中运行，限制其可以写入的位置；沙箱实现因操作系统而异（Linux 使用 bwrap 或 Landlock，macOS 使用 Seatbelt）。
- **网络抓取**：网页抓取默认不需要逐次审批，并且可以访问本机与内网地址，接入不受信任的环境时请注意。
- **数据上传**：默认情况下，在你提交反馈或对消息评分时，会话日志（包括上下文）可能被上传；DeepSeek 会话日志贡献器默认随模型请求上传未经确认的日志事件，可以通过设置 `session-log-deepseek.enabled: false` 关闭。
- **精简版 SDK 组合**：`sdk-minimal` 使用的是不设限的权限模式，Shell 可以修改运行时能看到的任何路径，建议只在可丢弃的工作区或容器中使用。

运行项目前请阅读仓库中的 `SAFETY.md`。

---

## 第 3 章 整体架构

### 3.1 分层全景

```mermaid
flowchart TB
  subgraph L1["应用层：决定“以什么形态使用”"]
    direction LR
    A1["Web UI"]
    A2["Desktop"]
    A3["headless"]
    A4["SDK"]
    A5["ACP"]
  end
  subgraph L2["组合层：决定“装哪些插件”"]
    direction LR
    B1["profile"]
    B2["bundle"]
    B3["cordis.patch.yml"]
  end
  subgraph L3["能力层：agent 能做什么"]
    direction LR
    C1["文件读写"]
    C2["Shell 命令"]
    C3["网络访问"]
    C4["subagent"]
    C5["MCP"]
    C6["skill"]
    C7["上下文压缩"]
  end
  subgraph L4["核心主干：agent 如何运转"]
    direction LR
    D1["agent-loop"]
    D2["tools"]
    D3["system-prompt"]
    D4["session"]
    D5["agent"]
    D6["scope"]
  end
  subgraph L5["模型层：如何调用模型"]
    direction LR
    E1["ctx.llm"]
    E2["模型适配器"]
  end
  L1 --> L2
  L2 --> L3
  L3 --> L4
  L4 --> L5
  L5 --> F["Cordis 框架"]
```

这些层是帮助理解的**概念划分**，不是严格的代码依赖关系：在实现上每一层都是挂载在 Cordis 上的插件。

### 3.2 启动时如何组装：profile、bundle 与 patch

dsh 启动的本质是：**生成一棵插件树**。这棵树由多个 YAML 文件按固定顺序“叠加”而成。

- **bundle（组合包）**：一个 npm 包，里面带一个 patch 文件，声明“我要插入或覆盖哪些插件配置项”。例如 `@deepseek-ai/dsh-base` 是绝大多数 profile 的基础，它贡献了模型适配器、工具、持久化、沙箱与审批策略、设置、凭证、遥测和插件管理器。
- **profile**：一个具名的启动方案，存放在 Harness home 目录（环境变量 `DSH_HOME`，默认是用户主目录下的 `.dsh`）的 `profiles/<名字>/` 中。它记录自己按顺序叠加哪些 bundle，并保存用户自己的 `cordis.patch.yml`。
- **patch（补丁文件）**：一个 YAML 列表，每一项是一个 **Cordis 配置项**，包含 `id`、`name`（插件来自哪个包或文件）、可选的 `config` 与 `disabled`。

各层的叠加顺序如下，**后面的层优先级更高**，可以覆盖前面的层：

```mermaid
flowchart BT
  P4["4. 命令行 --patch 覆盖层<br/>每次启动临时生效"] --> P3
  P3["3. $DSH_HOME/cordis.patch.yml<br/>本机所有 profile 共享"] --> P2
  P2["2. profile 自己的 cordis.patch.yml<br/>该 profile 的持久设置"] --> P1
  P1["1. profile 列出的各个 bundle<br/>例如 dsh-base、web-app"] --> ROOT["空的插件列表"]
```

两条需要记住的规则：

- **按行覆盖，不是深合并**：后一层覆盖某个配置项时，会替换它的**整个** `config`，所以必须把想保留的设置也一并写上。
- **同一服务只能有一个提供方**：例如沙箱文件系统与普通文件系统都提供 `ctx.fs`，同时加载会导致启动失败。

查看你的机器实际启动了哪些插件（任何一行都可以被你自己的 patch 替换）：

```sh
dsh --profile web --dump-config
```

### 3.3 四个核心概念：Context、服务、事件、效果

**Context（`ctx`）** 是每个插件运行时都会拿到的对象，是插件与外界交互的唯一入口。插件通过 `ctx` 注册工具、监听事件、调用其他服务。

**服务** 是挂在 `ctx` 上的具名能力。一个插件想要使用某个服务，需要在 `inject` 中声明：

```ts
export const inject = ['tools']   // 我需要 tools 服务

export function apply(ctx: Context) {
  ctx.tools.register(/* …… */)  // 运行到这里时，ctx.tools 一定已经就绪
}
```

容器会等所有被声明的服务就绪后才调用 `apply`，所以**插件的加载顺序由依赖关系决定，与在配置文件中写的先后位置无关**。如果所依赖的服务在运行中消失，依赖它的插件会被自动卸载，等服务恢复后重新加载。

**事件** 用于插件之间的松耦合通信：发布方不需要知道谁在监听。Cordis 提供五种事件分发方式：

| 方式 | 含义 | 典型用途 |
|---|---|---|
| `emit` | 同步广播，不关心返回值 | 通知类消息 |
| `parallel` | 所有监听器并发执行并一起等待 | 多个观察者各自处理 |
| `serial` | 按注册顺序逐个执行并等待，遇到有效返回值即停止 | 需要确定答案的检查 |
| `bail` | `serial` 的同步版本 | 轻量检查 |
| `waterfall` | 环绕式中间件：每个监听器可以调用 `next()` 把处理权交给下一个 | **拦截与策略**，例如审批、拒绝 |

**waterfall（瀑布式事件）** 需要特别理解。监听器收到参数和一个 `next()` 函数：调用 `next()` 表示“继续交给后面的监听器处理”，不调用则表示“到此为止，由我给出最终结果”。因此有一条铁律：**只做观察或记录的监听器必须调用 `next()`**，否则会无意中截断后续所有处理。

**效果（effect）** 指“注册即登记，卸载时自动撤销”。通过 `ctx.on()` 添加的监听器、`ctx.tools.register()` 注册的工具、`ctx.plugin()` 挂载的子插件，在插件被卸载时都会被自动清理。自己创建的资源（定时器、网络连接等）需要包在 `ctx.effect()` 里并返回一个清理函数：

```ts
ctx.effect(() => {
  const timer = setInterval(() => console.log('tick'), 1000)
  return () => clearInterval(timer)   // 插件卸载时执行
})
```

**fiber 与状态机**。每个被加载的插件实例在 Cordis 中叫做一个 fiber，它经历以下状态：

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> LOADING: 依赖的服务全部就绪
  LOADING --> ACTIVE: apply 执行成功
  LOADING --> FAILED: apply 抛出错误或配置校验失败
  ACTIVE --> UNLOADING: 被卸载（配置修改、热重载、依赖消失）
  UNLOADING --> DISPOSED: 清理完成
  FAILED --> [*]
  DISPOSED --> [*]
```

PENDING 是最常见的“插件没反应”的原因：它声明的依赖没有被任何插件提供。

### 3.4 一条消息的完整旅程

先定义两个术语：一个 **step（步骤）** 是“一次模型请求加上这次响应引发的全部工具执行”；一个 **turn（轮次）** 是“零个或多个 step”，从用户输入被接收开始，到没有任何待办事项时结束。

```mermaid
sequenceDiagram
  participant U as 用户
  participant L as agent loop
  participant S as 会话日志
  participant P as 系统提示词
  participant M as 模型
  participant T as 工具
  U->>L: 发送消息
  L->>S: 记录 turn/start
  L->>P: 组装系统提示词与工具 schema
  L->>S: 记录 user/message
  loop 直到模型不再调用工具
    L->>M: 发送请求
    M-->>L: 流式返回文本或工具调用
    L->>S: 记录 assistant/message
    opt 模型要求调用工具
      L->>T: 执行工具
      T-->>L: 返回工具结果
      L->>S: 记录 tool/call 与 tool/result
    end
  end
  L->>S: 记录 turn/end
  L-->>U: 显示回复
```

对算法工程师而言，这张图最重要的启示是：**模型每一轮看到的上下文，都是由 harness 从会话日志重新推导出来的**，而不是在内存里维护一份对话数组。

### 3.5 会话日志：事件溯源

会话日志是一个**仅追加**的事件列表，每一行记录一件已发生的事实，例如“用户发了消息”“助手回复了”“调用了某工具”“工具返回了结果”。dsh 的设计原则是：

> **模型可见，就意味着已记录。** 每一次发给模型的请求都必须能够从日志重建；任何新的、模型可见的输入，都必须对应一个会话事件。

这样做带来的好处：中断后可以恢复、可以从任意位置分叉出新的会话、界面显示可以直接从日志回放。日志以 JSONL 格式（每行一个 JSON）保存在 Harness home 的 `sessions/` 目录下，文件名形如 `session.v4.jsonl`，其中 `v4` 是会话格式版本。

### 3.6 三类事件

| 类别 | 特点 | 何时使用 |
|---|---|---|
| **会话事件** | 写入日志并持久保存，通过 `session/event` 广播 | 这件事必须在重载后仍然存在 |
| **agent 事件**（`agent/*`） | 只在运行时存在，携带一个活动的 agent | 观察或拦截正在进行的工作 |
| **能力事件**（`fs/*`、`tools/*`、`telemetry/*`） | 为某个能力附加策略或适配器 | 改变某个能力的行为而不修改 agent 循环 |

例如 `turn/start`、`tool/call`、`assistant/message` 是会话事件；`agent/pre-step`、`agent/turn-stopping` 是 agent 事件；`tools/pre-execute`、`tools/post-execute` 是能力事件。

### 3.7 能力 seam：可替换能力的三种角色

**seam** 是 dsh 的一个核心架构概念，指“一项可以被整体替换的能力”。一个完整的 seam 由三种角色组成：

- **Service Definition**：定义这项能力的接口（一个 Cordis 服务以及它的请求、结果类型）。
- **Service Provider**：接口的具体实现。可以有多个实现，通过配置文件选择使用哪一个。
- **Consumer（消费方）**：使用这项能力的插件，通常是一个面向模型的工具。

以“执行 Bash 命令”为例：

```mermaid
flowchart LR
  SD["Service Definition<br/>dsh-shell<br/>定义接口"]
  SP["Service Provider<br/>dsh-bash-local<br/>在本机执行"]
  CO["Consumer<br/>dsh-tool-bash<br/>把它变成模型可调用的工具"]
  CO -->|inject shell| SD
  SP -->|实现| SD
  SP -. 不直接依赖 .- CO
```

这种拆分的价值在于：**替换实现时，接口和消费方都不用改**。因为文件系统和子进程共用同一个执行环境，如果换成远程沙箱实现，Bash、终端、LSP 工具会一起迁移到远程，而不需要为每个工具各写一个“远程版”。

### 3.8 想加新功能，该挂在哪个扩展点

dsh 的设计原则是“新行为必须挂在文档化的扩展点上，而不是修改 agent 循环”。架构文档给出了下面这张对照表，开发前先查它可以少走弯路：

| 想实现的目标 | 应使用的机制 |
|---|---|
| 接入新的模型提供商 | 在 `ctx.llm` 上注册适配器 |
| 添加一种面向模型的能力 | 在 `ctx.tools` 上注册，其 schema 自动加入提示词组装 |
| 让某个会话使用不同的能力组合 | 组合 agent 预设（preset） |
| 接入 Shell 执行 | 注册 `ctx.shell` 后端 |
| 接入持久终端 | 注册 `ctx.terminals` 后端，并挂载 `dsh-tool-terminal` |
| 添加供人使用的命令 | 在 `ctx.commands` 上注册，不经过模型轮次直接分发 |
| 管理后台任务 | 在 `ctx.jobs` 上注册，由 `job_*` 工具读取或停止 |
| 添加文件系统访问或访问策略 | 注册 `ctx.fs` 提供方，或监听 `fs/*` 事件 |
| 限制子进程的权限 | 使用 `ctx.sandbox` 后端 |
| 拦截一次请求、工具调用或轮次 | 监听对应的 `agent/*` 或 `tools/*` 事件 |
| 向模型添加上下文 | 调用 `agent.inject()`，在下次被接纳的请求中生效 |
| 添加界面或编辑器集成 | 通过 `ctx.agents` 驱动，根据 `session/event` 渲染 |
| 添加需要持久保存的会话状态 | 扩展 `SessionEventMap`，从日志渲染和回放 |
| 生成会话标题 | 注册唯一的 `ctx.sessionTitle` 提供方 |
| 把会话保存到新的存储后端 | 实现 `SessionPersistence` 接口 |
| 把某项注册限制到单个 agent | 使用该 agent 自己的 `agent.ctx` |

---

## 第 4 章 模块地图：各目录与包的作用

### 4.1 怎么读 `packages/` 目录

所有包都放在 `packages/<分组>/<包名>/` 下，包名为 `@deepseek-ai/dsh-<包名>`。每个分组有一个 README 说明这一组包的职责；每个包也有自己的 README，说明用途、配置和扩展点。仓库顶层的其他目录：

| 目录 | 内容 |
|---|---|
| `packages/` | 所有 dsh 包 |
| `apps/` | 可启动的应用：命令行 `dsh`、Web 前端、Electron 桌面端 |
| `vendor/` | 内置的 Cordis 框架源码 |
| `python/` | Python SDK |
| `docs/` | 文档，每篇都有英文与 `.zh.md` 中文两个版本 |
| `benchmarks/` | 性能基准测试 |
| `scripts/` | 各类检查脚本与生成器 |
| `snapshots/` | 录制的会话快照，用于无密钥测试 |

### 4.2 核心主干（`packages/core`）

这是 agent 运转所必需的最小一组包：

| 包 | 作用 | 对应的 `ctx` 服务 |
|---|---|---|
| `dsh-session` | 会话事件的类型定义，`Session` 与 `SessionStore` 接口 | 库，无服务 |
| `dsh-session-store` | 会话存储：创建、分叉、刷新活动会话，其日志是所有历史记录的来源 | `ctx.sessions` |
| `dsh-system-prompt` | 由有序的片段、工具 schema 和变量组装系统提示词 | `ctx.systemPrompt` |
| `dsh-tools` | 工具注册表与带防护的执行流水线 | `ctx.tools` |
| `dsh-agent` | 插件编程所依据的 `Agent` 句柄、活动 agent 注册表与事件 | `ctx.agents` |
| `dsh-agent-loop` | 默认的 agent 驱动：创建 agent 并运行轮次与步骤 | `ctx.agentLoop` |
| `dsh-scope` | 作用域注册与事件路由，让每个 agent 有自己的工具和提示词 | 库，无服务 |

其中 `dsh-agent` 定义接口，`dsh-agent-loop` 是它的默认实现。**扩展插件只依赖 `dsh-agent`**，因此整个循环都可以被替换。

### 4.3 模型层（`packages/llm`）

| 包 | 作用 |
|---|---|
| `dsh-llm` | 消息与流式输出的词汇定义，以及适配器的接口 |
| `dsh-llm-deepseek` | DeepSeek 模型的适配器 |
| `dsh-llm-pi-ai` | 通过 pi-ai 接入其他模型提供商（Anthropic、OpenAI、Kimi、GLM 等） |
| `dsh-llm-retry` | 请求失败时的重试策略 |
| `dsh-token-meter` | token 用量计量 |

所有适配器都注册在 `ctx.llm` 上，模型调用统一经过 `ctx.llm`，因此换模型不需要改动 agent 循环或任何工具。`dsh-base` 的默认模型是提供商 `deepseek-official` 下的 `deepseek-flash`。

### 4.4 能力族：agent 能做什么

| 分组 | 提供的能力 | 代表包 |
|---|---|---|
| `fs` | 文件读写与编辑、文件搜索 | `dsh-tool-fs`（`read`/`write`/`edit`/`apply_patch`）、`dsh-tool-fs-search`（`glob`/`grep`） |
| `shell` | 执行 Shell 命令 | `dsh-shell`、`dsh-bash-local`、`dsh-tool-bash` |
| `sandbox` | 进程隔离，限制文件写入范围 | `dsh-sandbox-local` |
| `subprocess` | 启动子进程 | `dsh-subprocess-local` |
| `web` | 网页搜索与抓取 | `dsh-tool-web`（`web_search`/`web_fetch`） |
| `subagent` | 把任务委派给子 agent | `dsh-tool-subagent`（`subagent`）、`dsh-tool-subagent-control` |
| `team` | 多个 agent 共享任务看板 | `dsh-tool-agent-team` |
| `mcp` | 把外部 MCP 服务器提供的工具接入 | `dsh-mcp-client`、`dsh-mcp-resources` |
| `skill` | 按需加载的技能说明 | `dsh-tool-skill` |
| `compaction` | 上下文过长时进行压缩 | `dsh-compaction-basic` |
| `jobs` | 后台任务 | `dsh-tool-jobs`（`job_list`/`job_output`/`job_kill`） |
| `terminal` | 持久终端 | `dsh-tool-terminal` |
| `lsp` | 代码导航（跳转定义、查找引用） | `dsh-tool-lsp` |
| `plan` | 计划模式：先规划再执行 | `dsh-plan-mode` |
| `todo` | 模型可维护的任务清单 | `dsh-tool-todo`（`todo_write`） |
| `goal` | 同一会话内的长期目标 | `dsh-tool-goal` |
| `schedule` | 定时任务 | `dsh-tool-schedule` |
| `interaction` | 与人协作：审批、提问、斜杠命令 | `dsh-user-approval`、`dsh-tool-ask-user`、`dsh-commands` |

### 4.5 支撑层

| 分组 | 作用 |
|---|---|
| `session` | 会话持久化、会话投影、会话标题、遥测上传 |
| `session-query` | 会话检索：全文搜索、血缘追踪 |
| `settings` | 用户设置 |
| `credentials` | 凭证的保存与解析，配置中只存引用、不存明文 |
| `storage` | 非会话数据的存储 |
| `telemetry`、`identity`、`feedback` | 遥测、匿名身份、用户反馈 |
| `attachment` | 图片等附件的存储与校验 |

### 4.6 应用层

| 分组或目录 | 作用 |
|---|---|
| `packages/boot` | 启动胶水：解析 profile、装配插件 |
| `packages/host` | Web GUI 的服务端部分 |
| `packages/client` | Web GUI 的浏览器部分，同样是若干 `ui-*` 插件 |
| `packages/api`、`packages/typert` | 前后端之间的远程调用机制 |
| `packages/sdk` | TypeScript SDK 的 JSON-RPC 协议 |
| `packages/acp` | ACP 协议服务 |
| `apps/cli` | `dsh` 命令本身 |
| `apps/web`、`apps/desktop` | Web 前端与桌面应用 |

### 4.7 组合层：profile 与 bundle

随发行版提供的 profile 及其用途：

| profile | 用途 | 叠加的 bundle |
|---|---|---|
| `web` | 浏览器图形界面 | `dsh-base` + `dsh-web-app` |
| `headless` | 命令行一次性任务 | `dsh-base` + `dsh-headless` |
| `sdk` | SDK 程序调用 | `dsh-base` + `dsh-sdk-app` |
| `sdk-preset` | 带有 Web 版 agent 预设的 SDK 组合 | `dsh-base` + `dsh-sdk-app` + `dsh-sdk-preset` |
| `acp` | 自动化协议 | `dsh-base` + `dsh-acp-app` |
| `sdk-minimal` | 精简版 SDK 组合，不含 `dsh-base` | `dsh-sdk-minimal`（完整独立的一棵树） |
| `cua-mcp` | 计算机操作（Computer Use）的 MCP 服务 | `dsh-cua-mcp` |

### 4.8 内置工具一览

agent 默认可以使用的主要模型可见工具（引自官方工具目录）：

| 类别 | 工具 |
|---|---|
| 文件 | `read`、`write`、`edit`、`apply_patch`、`read_image`、`glob`、`grep` |
| 命令 | `bash`（Windows 上为 `pwsh`） |
| 网络 | `web_search`、`web_fetch` |
| 委派 | `subagent`、`send_message`、`list_agents`、`wait_agent`、`interrupt_agent` |
| 规划 | `todo_write`、`exit_plan_mode` |
| 后台任务 | `job_list`、`job_output`、`job_kill` |
| 其他 | `skill`、`lsp`、`present`、`ask_user_question`、`run_code`、MCP 资源工具、会话查询工具 |

### 4.9 模块关系总览

```mermaid
flowchart LR
  subgraph DEF["能力 seam 的三种角色"]
    direction TB
    SD["Service Definition<br/>例如 dsh-shell"]
    SP["Service Provider<br/>例如 dsh-bash-local"]
    CO["Consumer<br/>例如 dsh-tool-bash"]
    SP --> SD
    CO --> SD
  end
  LOOP["dsh-agent-loop"] --> AG["ctx.agents"]
  LOOP --> TOOLS["ctx.tools"]
  LOOP --> PROMPT["ctx.systemPrompt"]
  LOOP --> SESS["ctx.sessions"]
  LOOP --> LLM["ctx.llm"]
  CO -->|注册工具| TOOLS
  AD["模型适配器"] -->|注册| LLM
  PERSIST["会话持久化"] -->|实现| SESS
```

---

## 第 5 章 插件开发实战

本章的示例都在仓库的 `tmp/cordis-tutorial/` 目录下运行（`tmp/` 已被 Git 忽略）。这种方式**不需要 API Key**，也不需要构建整个项目，是最适合学习的方式。

### 5.1 准备工作

完成 `pnpm install` 之后，在仓库根目录执行：

```sh
mkdir -p tmp/cordis-tutorial
cd tmp/cordis-tutorial
```

之后每个示例都使用同一条命令启动：

```sh
node --import tsx ../../vendor/cordis/bin.js
```

这条命令做三件事：创建根 Context；挂载 Loader 插件；让 Loader 读取当前目录的 `cordis.yml` 并装配其中列出的插件。`--import tsx` 让 Node.js 能直接运行 TypeScript 文件。

每个示例我都放在独立的子目录里（如 `tmp/cordis-tutorial/ch3/`），在子目录中启动时命令改为 `node --import tsx ../../../vendor/cordis/bin.js`。

### 5.2 第一个插件（已实测）

一个插件就是一个导出了 `apply` 函数的 TypeScript 模块。新建 `hello.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

新建 `cordis.yml`：

```yaml
- name: './hello.ts'
```

运行后输出：

```text
hello from my first plugin
```

`name` 是可选的显示名称，用于在诊断信息里标识插件。Cordis 还接受另外两种插件写法：带 `apply` 方法的**对象形式**，以及继承 `Service` 的**类形式**（5.4 节会用到）。

### 5.3 生命周期与效果（已实测）

下面的示例创建一个子插件，让它每 200 毫秒打印一次 `tick`，700 毫秒后把它卸载。新建 `lifecycle.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'lifecycle-demo'

function heartbeat(ctx: Context) {
  console.log('heartbeat plugin loading')
  ctx.effect(() => {
    const timer = setInterval(() => console.log('tick'), 200)
    return () => {
      clearInterval(timer)
      console.log('heartbeat cleaned up')
    }
  })
}

export function apply(ctx: Context) {
  const fiber = ctx.plugin(heartbeat)
  ctx.effect(() => {
    const timer = setTimeout(async () => {
      await fiber.dispose()
      console.log('disposed')
      process.exit(0)
    }, 700)
    return () => clearTimeout(timer)
  })
}
```

实际输出：

```text
heartbeat plugin loading
tick
tick
tick
heartbeat cleaned up
disposed
```

`ctx.plugin(heartbeat)` 用代码挂载一个子插件，返回的 `fiber` 是这个插件实例的句柄；`fiber.dispose()` 会等所有清理工作（包括异步清理）完成后才结束。

### 5.4 服务与依赖注入（已实测）

**提供服务**：继承 `Service` 类并在构造函数中指定服务名。新建 `greeter.ts`：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    greeter: GreeterService
  }
}

export class GreeterService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'greeter')
  }

  greet(who: string) {
    return `Hello, ${who}!`
  }
}

export const name = 'greeter'

export function apply(ctx: Context) {
  ctx.plugin(GreeterService)
}
```

**使用服务**：在 `inject` 中声明依赖。新建 `consumer.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'consumer'
export const inject = ['greeter']

export function apply(ctx: Context) {
  console.log(ctx.greeter.greet('world'))
}
```

`cordis.yml`（故意把使用方写在提供方前面）：

```yaml
- name: './consumer.ts'
- name: './greeter.ts'
```

实际输出：

```text
Hello, world!
```

加载顺序与书写顺序无关。如果把 `./greeter.ts` 这一行删掉，`consumer` 会一直停在 PENDING 状态，不报错也不输出。

对于“有则用、无则罢”的可选依赖，不要写进 `inject`，而是在使用处调用 `ctx.get('名字')`，服务不存在时返回 `undefined`。

### 5.5 事件与 waterfall（已实测）

新建 `stats.ts`，这是一个计数服务，每次计数变化都会广播事件：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    stats: StatsService
  }
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}

export class StatsService extends Service {
  private counts = new Map<string, number>()

  constructor(ctx: Context) {
    super(ctx, 'stats')
  }

  bump(name: string) {
    const next = (this.counts.get(name) ?? 0) + 1
    this.counts.set(name, next)
    this.ctx.emit('stats/report', name, next)
  }
}

export const name = 'stats'

export function apply(ctx: Context) {
  ctx.plugin(StatsService)
}
```

`interface Events` 的声明合并与前面 `interface Context` 的做法一样，目的是让事件名和参数都有类型检查。事件名使用 `命名空间/动作` 的写法。

新建监听方 `reporter.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from './stats.ts'

export const name = 'reporter'
export const inject = ['stats']

export function apply(ctx: Context) {
  ctx.on('stats/report', (name, count) => {
    console.log(`[stats] ${name} -> ${count}`)
  })
  ctx.stats.bump('tool_call')
  ctx.stats.bump('tool_call')
  ctx.stats.bump('prompt')
}
```

`import type {} from './stats.ts'` 在运行时不加载任何东西，只是让编译器看到 `stats.ts` 里的类型声明。

实际输出：

```text
[stats] tool_call -> 1
[stats] tool_call -> 2
[stats] prompt -> 1
```

**waterfall 示例**。新建 `waterfall-demo.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Events {
    'demo/transform'(input: string, next: () => Promise<string>): Promise<string>
  }
}

export const name = 'waterfall-demo'

export function apply(ctx: Context) {
  // 监听器 1：把下游的结果转成大写
  ctx.on('demo/transform', async (input, next) => {
    const downstream = await next()
    return downstream.toUpperCase()
  })

  // 监听器 2：遇到包含 blocked 的输入时直接给出结果，不再往下传
  ctx.on('demo/transform', async (input, next) => {
    if (input.includes('blocked')) return '** blocked **'
    return next()
  })

  void (async () => {
    console.log(await ctx.waterfall('demo/transform', 'hello', async () => 'hello'))
    console.log(await ctx.waterfall('demo/transform', 'blocked words', async () => 'blocked words'))
  })()
}
```

实际输出：

```text
HELLO
** BLOCKED **
```

第二行的执行过程是：监听器 1 先运行并调用 `next()`；轮到监听器 2，它发现输入包含 `blocked`，不再调用 `next()` 而是直接返回替换消息；替换消息回到监听器 1，被转成大写。

### 5.6 配置与校验（已实测）

插件可以声明一个配置模式（schema），加载时由框架校验 `cordis.yml` 中传入的 `config`。dsh 使用 Schemastery 库来编写模式。新建 `config-demo.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'config-demo'

export interface Config {
  greeting: string
  targets: string[]
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  targets: Schema.array(String).default(['world']),
})

export function apply(ctx: Context, config: Config) {
  for (const target of config.targets) {
    console.log(`${config.greeting}, ${target}!`)
  }
}
```

这里同名导出了一个 TypeScript 接口和一个运行时的校验模式：接口供编译器使用，模式供框架校验并填充默认值。

`cordis.yml`：

```yaml
- name: './config-demo.ts'
  config:
    targets: ['alpha', 'beta']
```

实际输出：

```text
Hello, alpha!
Hello, beta!
```

`greeting` 没有配置，由模式中的默认值补齐。

**配置不合法时会怎样**。把配置改成 `targets: 'not-an-array'` 再运行：插件进入 FAILED 状态，不会以错误的配置启动。校验错误信息如下（已实测，通过 5.13 节的诊断方法读取）：

```text
ValidationError: invalid config:
  - $.targets expected array but got not-an-array (at targets, ……/cordis.yml:3:14)
```

dsh 的一条重要原则是“**配置错误要大声失败**”：能通过模式表达的约束写进模式，让错误在加载阶段就暴露，而不是运行到一半才出问题。

### 5.7 写一个模型可调用的工具（已实测）

这是插件开发中最常见的需求。新建 `greet-tool.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'greet-tool'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'greet',
    description: 'Greet the named person.',
    parameters: {
      name: { type: 'string', required: true, description: 'Who to greet' },
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args) {
      return `Hello, ${args.name}!`
    },
  }))
}
```

各字段的作用：

- `name`、`description`、`parameters`：模型看到的内容。`description` 要清楚地告诉模型什么时候该用这个工具；`parameters` 是参数的 JSON Schema。
- `execute`：真正执行的函数。框架已根据 `parameters` 校验过参数，所以 `args.name` 是可靠的。
- `output.schema`：`execute` 返回值的类型。返回值称为“规范值”，是一个 JSON 值。
- `output.render`：把规范值转换成模型看到的文本。

为了让示例不依赖模型也能验证，再写一个“观察者”插件 `tool-logger.ts`，它监听每一次工具调用结果：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-tools'

export const name = 'tool-logger'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.on('tools/result', (exec, result) => {
    const text = result.content
      .map(block => (block.type === 'text' ? block.text : ''))
      .join('')
    console.log(`[tool-logger] ${exec.name} -> ${text}`)
  })
}
```

以及一个代替模型去调用工具的插件 `drive.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'
import { brandString } from '@deepseek-ai/dsh-brand'
import type { ToolCallId } from '@deepseek-ai/dsh-llm'

export const name = 'drive'
export const inject = ['tools']

export function apply(ctx: Context) {
  setTimeout(async () => {
    const result = await ctx.tools.execute({
      calls: [{
        type: 'tool-call', id: brandString<ToolCallId>('demo-1'),
        name: 'greet', arguments: JSON.stringify({ name: 'Cordis' }),
      }],
      signal: new AbortController().signal,
    })
    console.log('tool replied:', JSON.stringify(result.results[0]?.result.content))
    process.exit(0)
  }, 300)
}
```

`brandString` 给字符串打上一个类型标记，用来区分“这只是字符串”和“这是一个工具调用 id”。

最后是 `cordis.yml`。**注意这里与官方教程不同**：官方的 Cordis 教程只列了 `dsh-system-prompt` 和 `dsh-tools` 两行，但在当前代码中，`dsh-system-prompt` 依赖 `sessionProjections` 服务，后者又依赖 `sessionData`；此外执行工具还需要一个工具注册表。因此需要先列出以下六个 harness 包，再加上三个本地插件（已实测）：

```yaml
- name: '@deepseek-ai/dsh-session-store'
- name: '@deepseek-ai/dsh-session-data-persisted'
- name: '@deepseek-ai/dsh-session-projection'
- name: '@deepseek-ai/dsh-system-prompt'
- name: '@deepseek-ai/dsh-tools'
- name: '@deepseek-ai/dsh-tool-registry-native'
- name: './tool-logger.ts'
- name: './greet-tool.ts'
- name: './drive.ts'
```

实际输出：

```text
[tool-logger] greet -> Hello, Cordis!
tool replied: [{"type":"text","text":"Hello, Cordis!"}]
```

`tool-logger` 先输出，因为 `tools/result` 事件在 `execute` 的返回值交给调用方之前就已发出。两个插件互不知晓对方的存在，是工具注册表和事件把它们连接起来的。

一次工具调用在内部经过的流水线如下：

```mermaid
flowchart LR
  CALL["模型发出工具调用"] --> PRE["tools/pre-execute<br/>策略：允许、拒绝或询问用户"]
  PRE -->|允许| EXEC["tools/execute<br/>包装执行过程：超时、重试、统计"]
  EXEC --> RUN["执行插件的 execute"]
  RUN --> POST["tools/post-execute<br/>可以替换展示内容"]
  POST --> RES["tools/result<br/>观察最终结果"]
  RES --> OUT["工具结果写回会话日志"]
  PRE -->|拒绝| DENY["返回拒绝原因作为工具结果"]
```

各环节的选择原则（引自官方文档）：需要允许、拒绝或询问用户的策略时用 `tools/pre-execute`；需要不可被后续撤销的最终拒绝时用 `ctx.tools.guard()`；需要加超时、重试或统计时用 `tools/execute`；需要改变结果内容时用 `tools/post-execute`；只是观察结果时用 `tools/result`。

在真实的 dsh 中，工具注册后其 schema 会自动加入系统提示词的组装，不需要额外操作。要让这个工具出现在 Web UI 里，只需在启动时加上覆盖层：

```yaml
- insert:
    - id: greet-tool
      name: '/absolute/path/to/greet-tool.ts'
```

### 5.8 Hook：拦截工具调用（已实测）

Hook（钩子）插件通过监听扩展点来改变系统行为，不需要修改 agent 循环。下面的插件在 `tools/pre-execute` 这个 waterfall 事件上拒绝特定的调用：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-tools'

export const name = 'deny-gate'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.on('tools/pre-execute', async (exec, next) => {
    const args = exec.arguments as { name?: string }
    if (exec.name === 'greet' && args.name === 'Blocked') {
      return { kind: 'deny', reason: 'Denied by policy.' }
    }
    return next()
  })
}
```

把 `drive.ts` 改成依次用 `Cordis` 和 `Blocked` 各调用一次，实际输出：

```text
[tool-logger] greet -> Hello, Cordis!
call(Cordis) -> [{"type":"text","text":"Hello, Cordis!"}]
[tool-logger] greet -> Error: Denied by policy.
call(Blocked) -> [{"type":"text","text":"Error: Denied by policy."}]
```

被拒绝的调用不会执行 `execute`，模型看到的是一条带有拒绝原因的错误结果，它可以据此调整行为。注意在钩子里，`exec.arguments` 已经是解析好的对象，不需要再 `JSON.parse`。

dsh 中一个“原生钩子”就是这样一个普通的 Cordis 插件。常见的扩展点还有：

| 想做的事 | 监听的事件 |
|---|---|
| 在模型请求前接受、改写或拒绝输入 | `agent/pre-step` |
| 在一次模型请求前调整控制参数 | `agent/request` |
| 包裹模型请求过程 | `llm/stream` |
| 观察工具的最终结果 | `tools/result` |
| 在轮次即将结束时决定是否继续 | `agent/turn-stopping`（按顺序执行，没有 `next()`） |

### 5.9 添加斜杠命令（引自官方文档）

斜杠命令让用户直接驱动 agent 的行为，而不会变成发给模型的消息。通过 `ctx.commands` 注册：

```ts
ctx.commands.register({
  name: 'plan',
  description: 'Enter plan mode',
  input: { hint: '<message>' },
  handler: ({ agent, rawInput }) => {
    // 直接针对 agent 执行，不会产生模型消息
    return { kind: 'success', text: 'plan mode selected' }
  },
})
```

命令名必须是小写字母、数字、`_` 或 `-`；名字后面的全部内容作为 `rawInput` 交给处理函数。每次执行都会记录到会话日志中。

### 5.10 往系统提示词里加内容（引自官方文档）

系统提示词由若干带顺序的片段组成，插件可以贡献自己的片段：

```ts
ctx.systemPrompt.section({
  name: 'tool:bash',
  order: 100,
  text: 'Prefer bash for file and process operations.',
})
```

片段文本可以使用 `{{变量名}}` 引用变量，变量通过 `ctx.systemPrompt.variable('名字', () => 值)` 注册，在每次组装时重新求值。

### 5.11 接入自定义模型：LLM 适配器

这一节与算法工程师的工作最相关。要让 dsh 使用你自己的模型或推理服务，需要实现一个 **LLM 适配器**：继承 `LlmAdapter` 并实现 `stream()` 方法，把 dsh 的统一请求转换成你的服务能接受的格式，再把响应转换回 dsh 的流式分片。

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'
import { LlmAdapter, type GenerateOptions, type StreamChunk } from '@deepseek-ai/dsh-llm'

class MyAdapter extends LlmAdapter {
  private apiKey: string

  constructor(apiKey: string) {
    super()
    this.apiKey = apiKey
  }

  async *stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    // 1. 把 options.messages 转换成你的服务所需的格式
    // 2. 调用流式 API
    // 3. 把响应转换成 StreamChunk 序列并 yield
  }
}

export interface Config {
  apiKey: string
  providers: string[]
}

export const Config: Schema<Config> = Schema.object({
  apiKey: Schema.string().required(),
  providers: Schema.array(Schema.string()).required(),
})

export const name = 'my-llm-adapter'
export const inject = ['llm']

export function apply(ctx: Context, config: Config) {
  const adapter = new MyAdapter(config.apiKey)
  ctx.llm.registerAdapter(config.providers, adapter)
}
```

`stream()` 必须按以下顺序产出分片：

```ts
// 1. 每个内容块以 block-start 开始
yield { type: 'block-start', index: 0, blockType: 'text' }
// 2. 用 text-delta 流式输出文本
yield { type: 'text-delta', index: 0, text: 'Hello' }
// 3. 每个内容块以 block-end 结束，并附上完整的块
yield { type: 'block-end', index: 0, block: { type: 'text', text: 'Hello' } }
// 4. 工具调用块：先 block-start，再逐段给出参数文本，最后 block-end
yield { type: 'block-start', index: 1, blockType: 'tool-call' }
yield { type: 'tool-call-delta', index: 1, id: brandString<ToolCallId>('call-123'), name: 'bash', argumentsDelta: '{"command":"ls"}' }
yield { type: 'block-end', index: 1, block: { type: 'tool-call', id: brandString<ToolCallId>('call-123'), name: 'bash', arguments: '{"command":"ls"}' } }
// 5. token 用量
yield { type: 'usage', usage: { inputTokens: 100, outputTokens: 50 } }
// 6. 结束原因；kind 为 'tool-calls' 时表示需要执行工具
yield { type: 'finish', reason: { kind: 'stop' } }
```

`registerAdapter` 的第一个参数是这个适配器负责的提供商路由列表。应用在创建 agent 时通过 `provider: 'my-provider', model: 'my-model-v1'` 选中它。仓库中 `packages/llm/llm-deepseek` 与 `packages/llm/llm-pi-ai` 是两个完整的参考实现。

如果你的模型服务兼容 OpenAI 等常见协议，通常**不需要写适配器**：在 **Settings → Models → Custom model API** 中填写提供商 ID、Base URL 和协议即可。

### 5.12 打包与安装插件

临时实验可以用 `--patch` 覆盖层；要让插件长期可用，可以把它打包成一个 **bundle**。一个最小的 bundle 包含三个文件：

```text
hello-plugin/
├── package.json       # 声明 dsh.bundle
├── cordis.patch.yml   # profile 列出此 bundle 时应用的补丁层
└── index.js           # 插件代码
```

`package.json`：

```json
{
  "name": "dsh-hello-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "index.js",
  "files": ["index.js", "cordis.patch.yml"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
}
```

`cordis.patch.yml` 中的 `name` 写包名，而不是本地文件路径：

```yaml
- insert:
    - id: hello
      name: dsh-hello-plugin
```

安装到某个 profile 中（这条命令会把包管理操作转发给 pnpm）：

```sh
dsh plugin --profile demo add ./hello-plugin
dsh --profile demo --dump-config    # 检查是否出现该层
dsh --profile demo                   # 启动
```

### 5.13 调试：插件没反应怎么办

**现象一：什么都不输出，进程正常退出。** 最常见的原因是插件处于 PENDING 状态，即 `inject` 中声明的服务没有提供方。可以写一个诊断插件，在运行片刻后打印所有插件的状态：

```ts
import { FiberState, type Context } from '@deepseek-ai/cordis'

export const name = 'diagnose'

export function apply(ctx: Context) {
  setTimeout(() => {
    for (const runtime of ctx.registry.values()) {
      for (const fiber of runtime.fibers) {
        if (fiber.state === FiberState.PENDING) {
          console.log(`${fiber.name} is PENDING — a required service is missing`)
        }
        if (fiber.state === FiberState.FAILED) {
          console.log(`${fiber.name} is FAILED`)
        }
      }
    }
    for (const message of ctx.logger.buffer) {
      if (message.type === 'error') console.log('[buffered error]', message.name, String(message.args[0]))
    }
    process.exit(0)
  }, 800)
}
```

我在实测中就是靠它发现：`dsh-system-prompt` 在等待 `sessionProjections`，从而找到了 5.7 节所需的完整依赖清单。

**现象二：加载失败但看不到错误信息。** 官方教程中提到，`apply` 抛出错误时进程会带着错误退出；但在当前代码中（已实测），Cordis 的日志服务默认只把消息保存在内存缓冲区里，并不打印到控制台，因此进程会以状态码 0 静默退出。上面的诊断插件通过读取 `ctx.logger.buffer` 把这些错误打印了出来。另外也要注意检查配置项里的路径或包名是否拼写正确，无法解析的模块同样只会记录在日志缓冲区中。

**现象三：修改了插件代码但没有生效。** 检查覆盖层里 `name` 的绝对路径是否指向你正在编辑的文件；确认已经重启了 dsh。如果启用了热重载（HMR，热模块替换）插件，保存文件后插件会自动卸载并重新加载。

### 5.14 读一个真实的工具包：`dsh-tool-todo`

教程里的 `greet` 工具足够简单，但与生产代码之间还有距离。以仓库自带的 `packages/todo/tool-todo` 为例，看看一个真实的工具包多了哪些东西。

**目录结构**。一个包通常包含：

| 文件 | 作用 |
|---|---|
| `package.json` | 包的名称、入口和依赖 |
| `src/index.ts` | 插件入口：导出 `name`、`inject`、`Config`、`apply` |
| `src/types.ts` | 只放类型，不放运行时代码 |
| `tests/` | 测试文件，位于包目录下而不是 `src/` 里 |
| `README.md` | 包的用途、配置、扩展点与已知限制 |

`package.json` 中有两个字段值得关注。`peerDependencies` 列出必须与宿主**共用同一份实例**的 dsh 包（例如 `@deepseek-ai/dsh-tools`、`@deepseek-ai/cordis`），`devDependencies` 中再列一份供类型检查和独立测试使用。这是 dsh 仓库的固定写法。

**必须由部署方决定的配置**。`dsh-tool-todo` 的 `Config` 中有一个没有默认值的必填字段：

```ts
export const Config: z<Config> = z.object({
  allowParallelInProgress: z.boolean().required(),
  // ……
})
```

`allowParallelInProgress` 决定是否允许同时有多个任务处于进行中。它没有默认值，是因为这个选择取决于部署环境的偏好，不应该由代码替用户决定。这体现了 dsh 的一条规则：**凡是不同部署可能想设置得不一样的值，都要做成配置字段**。

**参数校验与错误返回**。真实工具的参数往往有嵌套结构：

```ts
parameters: {
  todos: {
    type: 'array',
    required: true,
    description: 'The COMPLETE task list, replacing any previous list.',
    items: {
      type: 'object',
      additionalProperties: false,
      properties: {
        content: { type: 'string', required: true, description: 'What the task is — a short imperative line.' },
        status: { type: 'string', required: true, enum: ['pending', 'in_progress', 'completed'] },
      },
    },
  },
},
```

模式能表达的约束（类型、必填、枚举值）由框架自动校验；模式表达不了的约束（内容不能为空、不能重复）需要在 `execute` 中自己检查，不满足时抛出 `ToolArgsError`：

```ts
if (content.length === 0) {
  throw new ToolArgsError([`todos[${index}].content must be a non-empty string`])
}
```

**用会话事件保存状态**。`todo_write` 需要让任务清单在重启后依然存在，它的做法是把整个清单作为一个事件追加到会话日志：

```ts
execute(args, exec) {
  const todos = toTodoList(args.todos, allowParallelInProgress)
  if (!exec.agent) {
    throw new ToolContextUnavailableError('todo_write requires an owning agent session')
  }
  exec.agent.session.append('todo/write', { todos })
  return { todos, counts: { /* …… */ } }
}
```

这再次体现了“模型可见就意味着已记录”：工具需要持久保存的状态，都应当写成会话事件，界面则根据事件渲染。`exec.agent` 表示发起这次调用的 agent；没有所属 agent 时无处保存状态，因此直接报错。

**界面展示**。通过可选的 `presentCall` 和 `presentResult` 方法，工具可以声明自己在界面上如何显示（例如命令行卡片、文件差异卡片）。这些方法必须是**纯函数**：不做读写文件、不读会话状态、不使用当前时间，因为它们既在实时运行时被调用，也在回放历史时被调用。

从简单工具到完整能力的演进路径是：先写一个单独的工具插件；当这项能力需要多种实现时，再拆成 Service Definition、Service Provider、Consumer 三个包。

---

## 第 6 章 进阶话题

### 6.1 Python SDK

如果你更习惯用 Python，dsh 提供了 Python SDK。它并不在 Python 里重新实现 agent，而是启动一个 `dsh --profile sdk` 子进程，通过 JSON-RPC 与它通信。

环境要求：Python 3.10 或更新版本；不需要自己安装 Node.js，SDK 自带运行时。

```sh
python -m pip install deepseek-harness-sdk
export DEEPSEEK_API_KEY=sk-your-key-here
```

在程序中使用：

```python
from pathlib import Path

from deepseek_harness import DeepSeekHarness

workspace = Path("/absolute/path/to/disposable-workspace").resolve()
dsh_home = Path("/absolute/path/to/example-dsh-home").resolve()

with DeepSeekHarness(
    provider="deepseek-official",
    model="deepseek-v4-flash",
    max_tokens=49_152,
    cwd=str(workspace),
    dsh_home=str(dsh_home),
    profile="sdk-minimal",
) as harness:
    result = harness.run(
        "Inspect the repository and fix the failing tests.",
        session_id="example-001",
    )

print(result.final_response)
```

`DeepSeekHarness` 在进入 `with` 代码块时延迟启动 dsh 进程，并在整个代码块期间复用；`dsh_home` 指定一个独立的 Harness home 目录，用于隔离配置、插件与会话。

`sdk-minimal` 是一个精简的组合，只包含模型适配器、Shell 执行和持久化，不包含子 agent、团队模式、网页工具等。需要这些能力时改用标准的 `sdk` profile，并通过 `patches` 参数传入补丁文件。

### 6.2 会话格式与版本

会话日志的格式会随功能演进而变化。当前写入格式的版本号由 `packages/core/session/src/types.ts` 中的 `SESSION_FORMAT_VERSION` 常量唯一决定。读取旧会话时，dsh 通过一连串“相邻版本迁移”把它逐步转换到当前格式，原始文件不会被覆盖或删除。

dsh 的公开接口目前都处于**预稳定**状态，官方明确提示“会有不兼容的变更”。因此升级 dsh 版本时，应当阅读对应的升级指南（位于 `docs/upgrade-guide/`）。

### 6.3 测试

dsh 的测试分成几个层次（引自官方文档）：

| 层次 | 命令 | 说明 |
|---|---|---|
| 单元测试 | `pnpm run test` | 覆盖率门槛是 `pnpm run test:coverage`，要求 `packages/*/*/src` 按文件达到 100% |
| 真实 API 端到端 | `pnpm run test:e2e` | 需要真实的 API Key；没有 Key 时自动跳过 |
| 会话快照 | `pnpm run test:snapshot` | 回放录制的模型响应，不需要 Key，验证持久化结果是否变化 |

仓库规定：任何对模型可见内容的非平凡修改，都要在同一个 PR 中更新一个会话快照。

### 6.4 贡献代码时需要知道的规范

如果想向仓库提交代码，以下几条规范最常被用到：

- **新功能写成插件，而不是修改 agent 循环**。如果必须修改循环，需要同步更新架构文档。
- **所有注册都必须通过效果机制**（`ctx.effect()`、`ctx.on()` 等），保证卸载时可以完全撤销。
- **模型可见的内容必须记录在会话日志中**。
- **可配置的数值不要写死在代码里**，应当成为经过校验的 `Config` 字段。
- **配置错误要大声失败**，不能静默跳过。
- 文档与代码同步修改：每篇文档都有中英文两个版本，需要一起更新。

---

## 附录

### A. 术语表

以下译法与仓库官方术语表保持一致。括号内为首次出现时的中文注释。

| 英文 | 中文 | 含义 |
|---|---|---|
| agent harness | agent harness（智能体框架） | 承载模型、提供工具与记忆的软件 |
| agent loop | agent loop（智能体循环） | “模型 → 工具 → 模型”的循环 |
| turn | 轮次 | 从接收用户输入到无事可做的一次完整处理 |
| step | 步骤 | 一次模型请求及其引发的工具执行 |
| session | 会话 | 一次完整的对话及其持久化记录 |
| session event | 会话事件 | 写入会话日志的一条记录 |
| plugin | 插件 | 一个可加载的功能单元 |
| service | 服务 | 挂在 `ctx` 上的具名能力 |
| Service Definition / Service Provider | 保留英文 | 能力的接口定义 / 实现 |
| Consumer | 消费方 | 使用某项能力的插件 |
| seam | 保留英文 | 可整体替换的一项能力 |
| extension point | 扩展点 | 预留给插件介入的位置 |
| hook | 钩子 | 监听扩展点以改变行为的插件 |
| waterfall | waterfall（瀑布式事件） | 可被拦截或改写的事件分发方式 |
| fiber | 保留英文 | 一个已加载插件实例的运行时句柄 |
| HMR | HMR（热模块替换） | 修改文件后自动重新加载插件 |
| provider | 提供方 | 某项服务的实现来源 |
| model provider | 模型提供商 | 提供模型 API 的厂商 |
| adapter | 适配器 | 对接不同模型 API 的组件 |
| registry | 注册表 | 管理一类注册项（如工具）的组件 |
| tool call / tool result | 工具调用 / 工具结果 | 模型发起的调用及其返回 |
| system prompt | 系统提示词 | 发送给模型的首要指令 |
| context compaction | 上下文压缩（compaction） | 上下文过长时进行摘要 |
| subagent | 保留英文 | 由主 agent 委派任务的子 agent |
| sandbox | 沙箱 | 限制进程权限的隔离环境 |
| persistence | 持久化 | 把数据保存到磁盘 |
| profile / bundle | 保留英文 | 启动方案 / 可安装的组合包 |
| snapshot | 快照 | 测试中用于比对的录制结果 |

### B. 目录速查

| 路径 | 内容 |
|---|---|
| `packages/core/` | agent 循环、工具、提示词、会话等核心包 |
| `packages/llm/` | 模型适配器 |
| `packages/bundle/` | 各 profile 的 bundle |
| `packages/bundle/base/cordis.patch.yml` | 默认组合的完整插件列表，值得通读 |
| `apps/cli/` | `dsh` 命令 |
| `vendor/cordis/` | Cordis 框架源码 |
| `docs/architecture.md` | 架构总览 |
| `docs/cordis-tutorial/` | Cordis 实操教程（7 章） |
| `docs/user/develop/` | 插件开发教程 |
| `docs/cookbook/` | 各类扩展的操作手册 |
| `docs/tool-catalog.md` | 自动生成的工具目录 |
| `docs/subsystems/` | 每个子系统的详细参考 |

### C. 常用命令

| 命令 | 作用 |
|---|---|
| `npx @deepseek-ai/dsh web` | 启动 Web UI |
| `dsh --profile <名字>` | 启动指定 profile |
| `dsh --profile web --dump-config` | 查看实际装配的插件列表 |
| `dsh plugin --profile <名字> add <包>` | 向 profile 安装插件 |
| `dsh --profile headless "任务"` | 无头模式执行一次性任务 |
| `pnpm install` | 安装依赖 |
| `pnpm run build` | 构建 |
| `pnpm dsh <参数>` | 在源码仓库中运行 dsh |
| `pnpm run test` | 运行单元测试 |
| `pnpm run typecheck` | 类型检查 |

### D. 延伸阅读

- 项目首页与文档站：`README.md`、`docs/user/guide/index.md`
- 架构与扩展点一览：`docs/architecture.md`
- Cordis 概念精要：`docs/cordis-primer.md`
- 工具编写完整参考：`docs/cookbook/adding-a-tool.md`
- 各类扩展模式：`docs/cookbook/extension-cookbook.md`
- LLM 适配器指南：`docs/user/develop/practice/llm-adapter.md`
- 三角色能力设计：`docs/user/develop/practice/index.md`

### E. 本教程的实测记录

测试环境：Linux x64。源码教程使用 Node.js v24.1.0 与 pnpm 11.28.5（低于仓库要求的 24.22.3，但无密钥的 Cordis 示例可以正常运行）；发布版 dsh 验证使用 Node.js v24.24.0 与 `@deepseek-ai/dsh@0.3.0-rc.4`。

| 内容 | 结果 |
|---|---|
| 依赖安装 `pnpm install` | 通过 |
| 第一个插件、生命周期、服务、事件、waterfall、配置校验（5.2～5.6） | 通过，输出与文中一致 |
| 工具插件与完整依赖清单（5.7） | 通过 |
| `tools/pre-execute` 钩子（5.8） | 通过 |
| 发布版 `dsh web --patch` 加载本地插件（2.3） | 通过，Web 服务正常响应 |
| 斜杠命令、系统提示词片段、LLM 适配器、bundle 安装（5.9～5.12） | 未运行，内容引自官方文档 |
| 从源码构建完整项目（`pnpm run build`） | 未运行：测试环境内存不足 |

与官方文档不一致之处（以实际代码为准）：

1. **工具示例的依赖清单**：官方 Cordis 教程第 7 章只列了两行 harness 包，当前代码还需要会话存储、会话数据、会话投影和工具注册表，完整清单见 5.7 节。
2. **失败时的表现**：官方教程称插件抛出错误时进程会带错误退出；实测中错误只记录在 Cordis 的日志缓冲区里，进程以状态码 0 静默退出，需要用 5.13 节的方法读取。
3. **钩子中的参数**：`tools/pre-execute` 回调里的 `exec.arguments` 是已解析的对象，不需要再调用 `JSON.parse`。
