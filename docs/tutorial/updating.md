# Update from 2.x and 3.x

> Steps to update an app from AdminForth 2.x or 3.x to 4.x: connector packages, changed plugin options, replaced adapters, removed core options, and stored data to check.

This page lists the changes that an app made with AdminForth 2.x or 3.x needs to run on AdminForth 4.x.
Make a backup of the database first, and try the update on a copy of it.

## Replace the ChatGPT completion adapter

Do this first if you use `@adminforth/completion-adapter-open-ai-chat-gpt`. It accepts only AdminForth 2, so npm refuses the update while it is installed. Remove it and install its successor:

```bash
pnpm remove @adminforth/completion-adapter-open-ai-chat-gpt
pnpm add @adminforth/completion-adapter-openai-responses
```

```ts
//diff-remove
import CompletionAdapterOpenAIChatGPT from '@adminforth/completion-adapter-open-ai-chat-gpt';
//diff-add
import CompletionAdapterOpenAIResponses from '@adminforth/completion-adapter-openai-responses';

//diff-remove
adapter: new CompletionAdapterOpenAIChatGPT({
//diff-add
adapter: new CompletionAdapterOpenAIResponses({
  openAiApiKey: process.env.OPENAI_API_KEY as string,
}),
```

If you set `expert` options in the old adapter, for example `temperature`, move them to `extraRequestBodyParameters`. Not every model accepts them.

## Update all packages together

Plugins and adapters of today need AdminForth 4, so update everything in one command. Name each `@adminforth/` package from your `package.json`:

```bash
pnpm add adminforth@latest @adminforth/upload@latest @adminforth/i18n@latest
```

`adminforth` needs Node.js 22.14 or later, 24 or 26.

If the app comes from 2.x, also install the connector of each database that you use. Since 3.0.0 connectors are separate packages, see [Connectors](/docs/tutorial/connectors/):

```bash
pnpm add @adminforth/connector-sqlite
```

## Change the options of plugins

| Package | Since version | What to do |
| --- | --- | --- |
| `@adminforth/open-signup` | 2.0.0 | Add `expectedOrigin`, see [Open Signup](/docs/tutorial/Plugins/open-signup/). |
| `@adminforth/email-password-reset` | 3.0.0 | Add `expectedOrigin`, see [Email Password Reset](/docs/tutorial/Plugins/email-password-reset/). |
| `@adminforth/email-invite` | 3.0.0 | Add `expectedOrigin`, see [Email Invite](/docs/tutorial/Plugins/email-invite/). |
| `@adminforth/quick-filters` | 2.0.0 | Replace `columns` with `filters`, see [Quick filters](/docs/tutorial/Plugins/quick-filters/). |
| `@adminforth/i18n` | 2.0.0 | Set up the [Background Jobs plugin](/docs/tutorial/Plugins/background-jobs/), i18n needs it. |
| `@adminforth/two-factors-auth` | 3.0.0 | If you use passkeys, add `passkeys.keyValueAdapter`, see [Two-Factor Authentication](/docs/tutorial/Plugins/two-factors-auth/). |
| `@adminforth/agent` | 2.0.0 | Move the plugin from the resource to `globalPlugins` in `index.ts`, see [Agent](/docs/tutorial/Plugins/agent/). |
| `@adminforth/rich-editor`, `@adminforth/text-complete` | 2.0.0 | Remove `expert.stop`, it has no effect. |
| `@adminforth/markdown`, `@adminforth/dashboard` | 3.0.0 | If you use both, update both, otherwise the build of the panel fails. |
| `@adminforth/connector-mongo` | 2.0.0 | Use MongoDB 4.4 or later. Remove `useNewUrlParser` and `useUnifiedTopology` from the URL. |
| `@adminforth/connector-mysql` | 1.0.12 | If MySQL 8 has another host than `localhost` and runs without TLS, add `?allowPublicKeyRetrieval=true` to the URL, otherwise the app can not connect, see [MySQL](/docs/tutorial/connectors/#mysql). |
| `@adminforth/completion-adapter-anthropic-messages` | 2.0.0 | Remove `temperature`, `top_p` and `top_k` from `extraRequestBodyParameters`, the API refuses them. |

For example, for signup and quick filters:

```ts title="./resources/adminuser.ts"
new OpenSignupPlugin({
  ...
  //diff-add
  expectedOrigin: 'https://admin.example.com',
}),
new QuickFiltersPlugin({
  //diff-remove
  columns: [{ column: 'role' }],
  //diff-add
  filters: [{
    //diff-add
    name: 'Role',
    //diff-add
    enum: [
      //diff-add
      { label: 'Super Admin', filters: () => Filters.EQ('role', 'superadmin') },
      //diff-add
      { label: 'User', filters: () => Filters.EQ('role', 'user') },
      //diff-add
    ],
    //diff-add
  }],
}),
```

## Start the app

AdminForth 4 removed some old options of the core. If your app still uses one, the start or the request stops with a message that names the new option, for example:

```
Resource "aparts" options.bulkActions is no longer supported in AdminForth 4+, use options.actions with bulkHandler instead
```

Then open the pages with your own Vue components. The panel moved to Vite 8, vue-router 5, pinia 4, vue-i18n 11 and @vueuse/core 15, so components which import these libraries might need changes.

## Check stored data

- **Dates in MySQL.** Before 2.58.2 dates and times were saved in the time zone of the Node.js process, now they are saved in UTC. If your app did not run in UTC, rows saved before the update are shown shifted by this difference, and nothing warns about it. Correct them once, for example with `CONVERT_TZ`, see [MySQL](/docs/tutorial/connectors/#mysql).
- **Passkeys.** Passkeys that users added with `@adminforth/two-factors-auth` before 4.0.0 can fail with `Passkey verification failed`. Delete these rows from the passkeys table, then the users can add their passkeys again.
- **Import of records.** Since 4.28.7 new records with an own value in a column that has `fillOnCreate` and is hidden on the create page, for example an id or a creation date, are refused. To allow it, set `allowModifyWhenNotShowInCreate: true` on the column.

All changes of a package are listed on the releases page of its repository, for the core on [GitHub](https://github.com/devforth/adminforth/releases).
