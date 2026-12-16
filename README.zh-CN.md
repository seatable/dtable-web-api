# dtable-web-api

[English](./README.md)

SeaTable Web API 的 JavaScript 客户端，封装了工作空间、Base、共享、表单、工作流和后台管理等 HTTP 接口，也提供读取 Base 元数据、执行 SQL 查询和同步数据集等数据操作。

## 安装

```sh
npm install dtable-web-api
```

## 快速开始

将 `SEATABLE_SERVER` 设为 SeaTable 站点地址，例如 `https://seatable.example.com`，末尾去掉斜杠。将 `SEATABLE_ACCOUNT_TOKEN` 设为 SeaTable [账户令牌接口](https://api.seatable.com/reference/getaccounttokenfromusername)返回的账户令牌。该令牌以当前用户的权限访问资源。需要使用 Base 访问令牌的行、列等操作请参阅 [SeaTable API 参考](https://api.seatable.com/)。

将示例保存为 `example.cjs` 即可列出当前账户可访问的工作空间。在 Webpack、Babel 或 TypeScript 等支持 ESM 互操作的工程中，可以直接使用 `import DTableWebAPI from 'dtable-web-api'`。

```js
const DTableWebAPI = require('dtable-web-api').default;

async function main() {
  const client = new DTableWebAPI().init({
    server: process.env.SEATABLE_SERVER,
    token: process.env.SEATABLE_ACCOUNT_TOKEN,
  });

  const { data } = await client.listWorkspaces();
  console.log(data);
}

main().catch((error) => {
  console.error(error.response?.status ?? error.message);
  process.exitCode = 1;
});
```

```sh
SEATABLE_SERVER=https://seatable.example.com SEATABLE_ACCOUNT_TOKEN=<account-token> node example.cjs
```

客户端通过 `Authorization: Token <token>` 发送账户令牌。大多数方法返回 Axios Promise，从 `response.data` 读取响应体，HTTP 请求失败时可通过 `error.response?.status` 查看状态码。

## 其他认证方式

### 用户名和密码

使用 `server`、`username` 和 `password` 初始化客户端，调用接口前先执行 `await client.login()`：

```js
const client = new DTableWebAPI().init({ server, username, password });
await client.login();
const { data } = await client.listWorkspaces();
```

`login()` 通过 `POST /api2/auth-token/` 获取账户令牌并配置客户端，请求仅发送用户名和密码。如果账户要求双因素认证，先通过[账户令牌接口](https://api.seatable.com/reference/getaccounttokenfromusername)获取令牌，再按快速开始中的方式初始化。

### SeaTable 浏览器会话

在 SeaTable 页面中，将站点根地址或根路径传给 `siteRoot`，将 CSRF 令牌值传给 `xcsrfHeaders`：

```js
const client = new DTableWebAPI().initForDTableUsage({ siteRoot, xcsrfHeaders });
```

客户端设置 `X-CSRFToken` 请求头，同源请求沿用浏览器的会话 Cookie。

## 功能概览

| 功能 | 支持的操作 | 方法示例 |
| --- | --- | --- |
| 工作空间与 Base | 列出工作空间，创建、复制和整理 Base，管理快照和回收站。 | `listWorkspaces()`、`createTable()`、`listDTableSnapshots()` |
| 共享与访问 | 向用户或群组共享 Base 和视图，管理外部链接和 Base API 令牌。 | `listSharedTables()`、`createDTableUserViewShare()`、`listTableAPITokens()` |
| 数据、导入与导出 | 读取元数据，执行 SQL 查询，导入 Excel 或 CSV，导出 Base，同步公共数据集。 | `getDTableMetadata()`、`querySql()`、`addExportDTableTask()`、`syncCommonDataset()` |
| 文件与附件 | 获取上传链接，管理 Base 中的附件和文件夹。 | `getTableAssetUploadLink()`、`listDTableAsset()`、`listCustomAsset()` |
| 表单、应用与插件 | 配置和提交表单，管理通用应用，列出可用插件。 | `createDTableForm()`、`submitFormData()`、`listUserApps()`、`listAvailablePlugins()` |
| 工作流与自动化 | 管理工作流和任务，配置 Webhook 和自动化规则，运行脚本。 | `listWorkflows()`、`submitWorkflowTask()`、`createDTableWebhook()`、`listAutomationRules()`、`runScript()` |
| 账户与系统管理 | 管理账户、群组、用户和组织。系统管理员可以查看审计日志。 | `getAccountInfo()`、`listGroups()`、`sysAdminListUsers()`、`sysAdminListAuditLogs()` |

方法名中的 `DTable` 通常指 SeaTable 的 Base。例如，`createTable()` 创建的是 Base。接口是否可用取决于 SeaTable 部署和账户权限。完整的方法签名和请求参数见[客户端源码](./src/dtable-web-api.js)。

## 开发与测试

在仓库根目录安装依赖并构建 `lib/` 中的包入口：

```sh
npm ci
npm run build
```

修改 [`src/dtable-web-api.js`](./src/dtable-web-api.js) 后，可执行 `npm run lint` 检查并自动修复代码格式问题。

[Jest 集成测试](./tests/dtable-web-api.test.js)需要一个正在运行的 SeaTable 实例，以及可用用户名和密码登录、有权创建 Base 的测试账户。在仓库根目录创建 `config/config.js`，运行测试时提供以下环境变量。`config/` 已被 Git 忽略。

```js
export default {
  server: process.env.SEATABLE_SERVER,
  username: process.env.SEATABLE_USERNAME,
  password: process.env.SEATABLE_PASSWORD,
};
```

```sh
npm test
```

请使用测试实例或测试账户。测试会创建名为 `Test create table` 的 Base，运行结束后会保留该 Base。
