# dtable-web-api

[简体中文](./README.zh-CN.md)

A JavaScript client for SeaTable's Web API. It wraps HTTP endpoints for managing workspaces, bases, sharing, forms, workflows, and administration. The client also exposes selected data operations, including base metadata, SQL queries, and dataset synchronization.

## Installation

```sh
npm install dtable-web-api
```

## Quick start

Set `SEATABLE_SERVER` to your SeaTable site URL without a trailing slash, such as `https://seatable.example.com`. Set `SEATABLE_ACCOUNT_TOKEN` to the account token returned by SeaTable's [account-token endpoint](https://api.seatable.com/reference/getaccounttokenfromusername). This is an account credential with access to resources available to that user. For row and column operations that require a base token, see the [SeaTable API reference](https://api.seatable.com/).

Save this example as `example.cjs` to list the account's workspaces. In bundler or ESM-interop setups (such as Webpack, Babel, or TypeScript), you can use `import DTableWebAPI from 'dtable-web-api'`.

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

The client sends the account token as `Authorization: Token <token>`. Most methods return an Axios promise. Read the response body from `response.data` and check `error.response?.status` for HTTP errors.

## Other authentication options

### Username and password

Initialize with `server`, `username`, and `password`, then call `await client.login()` before making API requests:

```js
const client = new DTableWebAPI().init({ server, username, password });
await client.login();
const { data } = await client.listWorkspaces();
```

`login()` obtains the account token from `POST /api2/auth-token/` and configures the client. It sends only the username and password. For accounts that require a second factor, obtain an account token via the [account-token endpoint](https://api.seatable.com/reference/getaccounttokenfromusername) and use the token-based setup above.

### SeaTable browser session

On a SeaTable page, pass the site's root URL or path as `siteRoot` and the CSRF token value as `xcsrfHeaders`:

```js
const client = new DTableWebAPI().initForDTableUsage({ siteRoot, xcsrfHeaders });
```

The client sets the `X-CSRFToken` header and requests on the same origin use the browser's session cookies.

## API overview

| Area | Operations | Example methods |
| --- | --- | --- |
| Workspaces and bases | List workspaces. Create, copy, and organize bases. Manage snapshots and trash. | `listWorkspaces()`, `createTable()`, `listDTableSnapshots()` |
| Sharing and access | Share bases and views with users or groups, manage external links and base API tokens. | `listSharedTables()`, `createDTableUserViewShare()`, `listTableAPITokens()` |
| Data, import, and export | Read metadata, run SQL queries, import Excel or CSV, export bases, and sync common datasets. | `getDTableMetadata()`, `querySql()`, `addExportDTableTask()`, `syncCommonDataset()` |
| Files and attachments | Request upload links and manage base assets and asset folders. | `getTableAssetUploadLink()`, `listDTableAsset()`, `listCustomAsset()` |
| Forms, apps, and plugins | Configure and submit forms, manage Universal Apps, and list available plugins. | `createDTableForm()`, `submitFormData()`, `listUserApps()`, `listAvailablePlugins()` |
| Workflows and automation | Manage workflows and their tasks, configure webhooks and automation rules, and run scripts. | `listWorkflows()`, `submitWorkflowTask()`, `createDTableWebhook()`, `listAutomationRules()`, `runScript()` |
| Accounts and administration | Manage accounts, groups, users, and organizations. Read audit logs with system administrator access. | `getAccountInfo()`, `listGroups()`, `sysAdminListUsers()`, `sysAdminListAuditLogs()` |

Method names containing `DTable` typically refer to a SeaTable base. For example, `createTable()` creates a base. Available endpoints and permissions depend on your SeaTable deployment and account role. See [the client source](./src/dtable-web-api.js) for exact method signatures and request parameters.

## Development and testing

From the repository root, install dependencies and build the package entry point in `lib/`:

```sh
npm ci
npm run build
```

After editing [`src/dtable-web-api.js`](./src/dtable-web-api.js), run `npm run lint` to check and auto-fix lint issues.

The [Jest integration tests](./tests/dtable-web-api.test.js) need a running SeaTable instance and a test account that can log in with a username and password and create a base. Create `config/config.js` in the repository root, and supply the following environment variables when running the tests. Git ignores the `config/` directory.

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

Use a test instance or account. The suite creates a base named `Test create table` and leaves it in place.
