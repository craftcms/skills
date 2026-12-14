# After the upgrade: configuration, verification, removing the adapter

The official version of most of this is the [compatibility docs](https://craftcms.com/docs/6.x/compatibility.html). This page is the working checklist. Items marked **adapter only** keep working while `craftcms/yii2-adapter` is installed, and must be changed before it is removed (Stage 4). The rest need attention in Stage 3.

## Configuration

Craft's own config files now live in `config/craft/`. Laravel's live in `config/` and read `.env`.

- **`config/craft/general.php`**
  - Paths and removed settings: craft6-revamp rewrites `dirname(__DIR__)` and `CRAFT_BASE_PATH` paths to `base_path()`/`public_path()`, and removes `omitScriptNameInUrls`, `pathParam` and `enableTwigSandbox`. Fix by hand anything it lists in its Next steps instead.
  - Moved to Laravel config: `timezone` (`config/app.php`), `defaultCookieDomain` (`config/session.php` `domain`), `phpSessionName` (`config/session.php` `cookie`), `blowfishHashCost` (`config/hashing.php`), `elevatedSessionDuration` (`config/auth.php` `password_timeout`), `testToEmailAddress` (`Mail::alwaysTo()` in a service provider, or the `log` mailer). `systemMessageTemplate` moved to Settings > Email.
  - `loginPath` now defaults to `false`. Set it if the site has a front-end login form.
  - Classes: the fluent `craft\config\GeneralConfig` keeps working through the adapter. The native class is `CraftCms\Cms\Config\GeneralConfig` (the 6.x starter uses it). Switching is part of Stage 4: change the `use` line, drop `use craft\helpers\App` if unused (use `env()`), and check each setting still exists on the native class.
  - Multi-environment arrays (`'*' => [...]`) and app-type files (`general.web.php`): **adapter only**. Flatten them using environment variables.
- **`config/craft/db.php`**: not read. Move settings to `.env` (`DB_*`) or `config/database.php`.
- **`config/craft/app.php`** (Yii components, modules, bootstrap): **adapter only**. Cache, session, queue, mutex and Redis config move to `config/cache.php`, `config/session.php`, `config/queue.php` and `config/database.php`. Modules become service providers.
- **`config/craft/routes.php`**: **adapter only**. Translate to `routes/web.php` (examples in the [compatibility docs](https://craftcms.com/docs/6.x/compatibility.html#custom-rules)), and register the file in `bootstrap/app.php` `withRouting(web: ...)` as the 6.x starter does.
- **`config/craft/htmlpurifier/`**: replaced by Symfony HtmlSanitizer. Delete an unmodified `Default.json`. Translate custom configs to `config/craft/sanitizers/*.php` (check the directory name against the installed source: the docs spell it two ways).
- **Constants** set in the old `bootstrap.php` or `index.php` (`CRAFT_ENVIRONMENT`, `CRAFT_STORAGE_PATH`, ...): mostly gone. Use Laravel's `.env` and path helpers.

## Environment variables

- The tool renames them in `.env`, `.ddev/.env*` and `.env.example*`, and flags them in config, `.github/`, Docker and deploy files. Check hosting dashboards and secrets yourself. The old names: `CRAFT_DB_*` → `DB_*`, `CRAFT_DEV_MODE` → `APP_DEBUG`, `CRAFT_SECURITY_KEY` removed, `APP_KEY` added (`php artisan key:generate`).
- The tool sets `APP_ENV` (from `CRAFT_ENVIRONMENT`, `dev` becomes `local`) and `APP_URL` (from `PRIMARY_SITE_URL`, only in files that define it) in `.env` and `.env.example*`. The stock `.env.example*` files have no `PRIMARY_SITE_URL`, so add `APP_URL` to them by hand. Without `APP_ENV`, Laravel assumes `production`. Check the values per environment, and add settings the examples lack (the stock `.env.example.dev` has no database settings) and `MAIL_MAILER`.
- `.gitignore`: the tool adds `/public/vendor/craft`, `/public/storage` and `/storage/*.key`; add `*.log` if it isn't covered.
- `DB_CONNECTION` must be `mysql` or `pgsql`. Craft 5 used `mysql`/`pgsql` too, so the renamed value usually works.
- Keep other `CRAFT_*` variables used for general config overrides (`CRAFT_ALLOW_ADMIN_CHANGES`, ...); check each still applies against `CraftCms\Cms\Config\GeneralConfig`.
- Set `APP_NAME`. Craft uses `config('app.name')` as the control panel title and its app ID, in place of `CRAFT_APP_ID`. Without it, both are "Laravel".
- When you search `.env` for variable names, allow digits: a pattern such as `^[A-Z_]+=` silently skips `S3_ACCESS_KEY_ID`.

## Email

Configure a mailer in `config/mail.php` (`MAIL_MAILER`, `MAIL_HOST`, ... in `.env`) that matches the old Settings > Email transport. Sendmail → `sendmail` (see below), SMTP → `smtp`, Mailgun/Postmark/SES → the Laravel transport (may need a Composer package). Test with `php artisan craft:mailer:test`, and check where the message went: with `MAIL_MAILER=log` it "succeeds" without sending. While the adapter is installed, the transport saved in Settings > Email (including a mail plugin's) keeps working as the `craft-transport` mailer, unless `MAIL_MAILER` or a mailer in Settings > Email is set. Before removing a mail transport plugin, `composer require` the Symfony transport it pulled in (for example `symfony/mailgun-mailer` and `symfony/http-client`), or sending fails. Set `MAIL_FROM_ADDRESS` and `MAIL_FROM_NAME`; without them Laravel sends as `hello@example.com`. Password reset and verification emails are now queued, so a queue worker must run. If the old transport can't be reproduced locally, use `MAIL_MAILER=log` (or Mailpit) for development and keep the real settings for production in the deployment's `.env`.

Sendmail: Craft 5's Sendmail transport, with no command set, used PHP's `sendmail_path` setting. Laravel's `sendmail` mailer ignores it and runs `/usr/sbin/sendmail -bs -i`, which may not exist (DDEV has no `/usr/sbin/sendmail`; its `sendmail_path` points at Mailpit) or may differ from what the server used. Set `MAIL_SENDMAIL_PATH`, or keep Craft 5's behavior in `config/mail.php`: `'path' => env('MAIL_SENDMAIL_PATH', ini_get('sendmail_path') ?: '/usr/sbin/sendmail -bs -i')`.

## Filesystems and assets

Craft filesystems are gone. Each becomes a Laravel disk in `config/filesystems.php`, keyed by the filesystem's **handle**. The tool prints a suggestion for each. Local filesystems map to the `local` driver with `root` and `url`. The suggestions use `public_path()`, `storage_path()` and `env()`; check the paths and that each `env()` variable is set. Add the disks before `craft:up`. Then check that asset URLs and image transforms still resolve, including on every site.

- A project with a single S3 bucket can use Laravel's stock `s3` disk instead of a handle-keyed copy: set the `AWS_*` variables it reads (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_URL` for a CDN), change the volume's `disk` in project config (`config/craft/project/volumes/*.yaml`) to `s3`, and run `php artisan craft:project-config:apply`. Install `league/flysystem-aws-s3-v3` for the `s3` driver, and remove the `craftcms/aws-s3` plugin.
- Craft 6 stores transforms under a `_<volume-uid>/` prefix, so transforms generated on Craft 5 aren't reused: each is generated again on first view, which needs write access to the bucket. Features the filesystem plugin provided, such as CloudFront invalidation, don't carry over to a Laravel disk.
- Test the disk directly before blaming the upgrade: read, list, and write then delete a test file with `Storage::disk('<disk>')`. A key AWS rejects with `InvalidAccessKeyId` was deleted or rotated in AWS, and fails on Craft 5 too. Transforms that can't read their source return a placeholder SVG with status 500, and their queue jobs fail. After fixing access, `php artisan craft:clear-caches:transform-indexes` clears the transforms already marked as failed.

## Templates

Templates live in `resources/views/`. Front-end build config moves with them, wherever it lives (the project root, or the repository root when Craft is in a subdirectory): Tailwind `content` globs and `@source` paths that point at `templates/` stop matching, so classes used only in templates silently disappear from the CSS, and Vite, webpack or Mix output written to `web/` lands in a folder that no longer exists. Point them at `resources/views/` and `public/`, and rebuild. The preflight script lists the paths it finds.

The adapter keeps most Twig working. Before removing it:

- `craft.app.*` → facades (`Request.get()`, `Sites`, `Entries`, ...). See the table in the [compatibility docs](https://craftcms.com/docs/6.x/compatibility.html#services).
- `view.*` (`registerJs`, `registerCssFile`, `getAssetManager`, ...) → `HtmlStack`, `include()`, `renderObjectTemplate()`. The `{% css %}`, `{% js %}`, `{% script %}` and `{% html %}` tags are native in Craft 6 and need no change, but `{% css '/file.css' %}` and `{% js '/file.js' %}` no longer append the `?v=<timestamp>` that Craft 5's asset manager added, so browsers can keep a stale file after a deploy. Version the file names in the build if that matters.
- Filters: `filterByValue` → `where`, `firstWhere` with closures only, `index` → `collect(x).keyBy()`, `purify` → `sanitize`, `ucfirst` → `capitalize`.
- Front-end forms: errors come from the global `errors` (`errors.has('field')`, `errors.get('field')`), submitted values from `old('field')`.
- `craft.categories`, `craft.tags`, `craft.globalSets` and global set variables: if the `entrify/*` commands ran, the content is now entries: query entries, or singles via the `Sections` facade. If they didn't, these stay legacy elements that only work with the adapter (**adapter only**).
- `where()`, `andWhere()`, `orWhere()` with Yii-style array conditions: Laravel query builder syntax.
- SQL expressions as strings in `orderBy()`, `select()` or `groupBy()`, such as `orderBy('FIELD(id, 3, 1)')` or `select('count(*) as total')`: Craft 6 throws an error for these. Wrap them in `expression('…')` in Twig (`DB::raw()` in PHP). `orderBy('random()')` and `orderBy('rand()')` still work.
- `asset.setTransform({...})` followed by `asset.url`, `asset.width` or `asset.getImg()`: use the result of `asset.transform({...})` instead (`.url`, `.width`, `.height`, `.mimeType`), for example `{% set image = asset.transform({ width: 650 }) %}` and then `image.url`. Passing a transform to `asset.url()` is deprecated too. For `asset.getSrcset(['1x', '2x'])` after `setTransform()`, pass the transform as the second argument: `asset.getSrcset(['1x', '2x'], { width: 650 })`. Check the sizes in the result (the `transformString` column of `imagetransformindex`), not only that the URLs render: with the adapter, `setTransform()` followed by `getSrcset()` builds the larger sizes from the original image.

## Modules

A Craft 5 module is loaded through the adapter, so code using `Craft::$app`, Yii events and controllers usually keeps working; check each feature anyway (Stage 3), since some Craft 5 APIs were removed rather than proxied. To modernize it, turn it into a Laravel service provider in `app/` (registered in `bootstrap/providers.php`). The `craft-6-plugin-upgrade` skill (https://github.com/craftcms/skills/tree/main/skills/craft-6-plugin-upgrade) covers the code changes: events, services, controllers, console commands, Twig extensions and templates.

## Deployment

Paths changed (`web/` → `public/`, `config/` → `config/craft/`, `storage/` gets `framework/`), PHP is 8.5, and the CLI is `php artisan` with `:` separators (`php craft` still works and accepts the old `/` syntax). Review the web server docroot, symlinked or persistent directories, deploy scripts, CI, cron jobs and queue workers (`php artisan queue:work`).

- **Server before code.** Switch the server to PHP 8.5, point the docroot at `public/` and update `.env` before the first deploy. A deploy that copies the new files first takes the site down: the old web root is gone, and `artisan` fails on an older PHP. Add a step that checks the server's PHP before any files change, for example `ssh <host> 'php8.5 -r "exit(PHP_VERSION_ID >= 80500 ? 0 : 1);"'`.
- **The CLI PHP version.** On hosts with several PHP versions (Ploi, Forge), changing a site's PHP version doesn't change which version the plain `php` command runs. Call the versioned binary in deploy scripts and cron jobs (`php8.5 artisan ...`).
- **The scheduler is required.** Craft 6 updates entry statuses (a future-dated post going live) from Laravel's scheduler every minute, so the server needs `* * * * * php artisan schedule:run`. `php artisan schedule:list` shows what it runs. The queue still runs from web requests by default (`queue.runAutomatically`).
- **Keep `storage/` between deploys.** Laravel's file sessions, cache and compiled views live under `storage/framework/`. A deploy that syncs with deletion (`rsync --delete`) or replaces the whole directory signs everyone out on each deploy and drops logs. Exclude the contents, not the folders, so the folders still exist on the first deploy: `--exclude="/storage/framework/sessions/*"`, and the same for `storage/framework/cache`, `storage/framework/views`, `storage/logs` and `storage/app`.

## Verification

Collect evidence, not impressions. Serve the site as described in [environments.md](environments.md#running-a-local-server), with `APP_URL` and the site's base URL (often `PRIMARY_SITE_URL`) matching.

- **CLI:** `php artisan about`, `php artisan list | grep craft:`, `php artisan craft:up` (nothing to run). `php artisan migrate:status` only lists the app's own `database/migrations/`; "No migrations found" is normal when the project has none.
- **Front end:** `curl -s -o /dev/null -w '%{http_code} %{url_effective}\n' -L <url>` for the home page and sample entries. Check the HTML has the expected content, not an error page. Compare every element URL with the Stage 0 baseline, status codes included: an entry whose section template is missing returned 404 on Craft 5 and returns 500 on Craft 6, and an element URL with no template rendered `index.twig` on Craft 5 and with the adapter, and returns 404 without it. Compare visible text with tags stripped and whitespace collapsed: Craft 6's Markdown output differs in whitespace and escaping without changing what's shown.
- **Control panel:** `/admin/login` (or the `cpTrigger`) returns 200. Sign in with a real browser (for example `agent-browser`) and wait until the URL leaves the login page before navigating anywhere: navigating while the login request is in flight cancels it. With agent-browser, `wait --fn 'location.pathname !== "/admin/login"'` works; `wait --url` with a prefix can return too early. Then open the dashboard, an entry and Settings and check each final URL. A 200 on `/admin/login` after a redirect is a failure. Check the browser console after each save, not only on page load. Use a fresh browser session for the final JavaScript error check; old errors persist in a session.
- **Saving:** edit an entry in the control panel, save, and read the value back from the database or the front end. Don't rely on the "Entry saved" toast alone.
- **Queue:** after a save, `SELECT COUNT(*) FROM jobs` is non-zero; `php artisan queue:work --stop-when-empty` processes the jobs (`DONE`) and stops; then `jobs` and `failed_jobs` are empty and `php artisan queue:failed` reports none. An empty `--once` run proves nothing. Use Laravel's queue commands rather than the legacy `queue/*` ones.
- **Mail:** `php artisan craft:mailer:test --to=you@example.com --no-interaction`. With `MAIL_MAILER=log` the message appears in `storage/logs/`; that proves templates render, not that mail is delivered.
- **Logs:** note the size of `storage/logs/laravel.log` (or the daily file) before verifying, and check only what was written after it for `ERROR`/`CRITICAL`.
- **Deprecations:** `SELECT message, file, line, traces FROM deprecationerrors` (with the table prefix), or Utilities > Deprecation Warnings. Read the `traces` column to see whose code raised each one.

### A test entry on an empty project

A fresh project has no sections, so there's nothing to save. Create, through the control panel or CLI:

1. An entry type (Settings > Entry Types). Keep the title field, or set a Default Title Format: an entry type without either can't be saved meaningfully.
2. A channel section using it, with an entry URI format (for example `news/{slug}`) and a template (for example `news/_entry`). `php artisan craft:sections:create --name=News --handle=news --type=channel --entryTypes=<handle> --uriFormat='news/{slug}' --template=news/_entry` does this from the CLI.
3. A minimal template at `resources/views/news/_entry.twig`, such as `<h1>{{ entry.title }}</h1>`.

Then create and save an entry, and request its URL.

## Removing the adapter

See the [compatibility docs](https://craftcms.com/docs/6.x/compatibility.html#ejecting-the-adapter). In short: no plugin requires it (`composer why craftcms/yii2-adapter`), every **adapter only** item above is done, Utilities > Yii2 Loose Ends (`/admin/utilities/yii2-loose-ends`) lists nothing the project owns, no project-owned deprecation warnings come back while the site is exercised, then `composer remove craftcms/yii2-adapter` and verify again. craft6-revamp drops `yiisoft/yii2-shell`, and `php artisan tinker` needs `laravel/tinker`, which the project may not have: for a one-off check, a PHP script that requires `vendor/autoload.php` and `bootstrap/app.php` and bootstraps the console kernel works. Expect errors from anything that still uses `craft\...` or Yii classes, including `config/craft/general.php` if it still uses `craft\config\GeneralConfig` or `craft\helpers\App`.
