---
name: craft-development
description: Develops and maintains Craft CMS 4, 5 and 6 projects (sites), starting with updating Craft and plugins - getting a database that matches the committed project config, running composer update and craft up, handling Composer security advisory blocks, and reviewing the project config changes before committing. Use when asked to update Craft, update plugins, update Composer dependencies, or run migrations on a Craft project. For major-version upgrades, such as Craft 5 to Craft 6, use craft-6-project-upgrade or Craft's upgrade guide instead.
license: MIT
compatibility: Craft CMS 4, 5 and 6 projects (written against 5.12; Craft 4 and 6 command names checked against their source in December 2026), PHP and Composer 2.9 or later, and a MySQL, MariaDB or PostgreSQL database for the project.
---

# Developing Craft CMS projects

A Craft project keeps its schema and settings (sections, fields, entry types, plugin settings, schema versions) in two places: the database and the YAML files in `config/project/`, called project config. Most work on a Craft project has to keep the two in sync, and the committed YAML is what other environments apply when they deploy.

Use the project's own tooling. With DDEV, prefix commands with `ddev` (`ddev composer`, `ddev craft`, `ddev artisan`). Otherwise run them with the PHP version and extensions the project's `composer.json` requires.

## Commands by Craft version

Craft 4 and 5 projects run Craft's Yii console commands through `php craft`. Craft 6 projects are Laravel applications, so Craft's commands run through `php artisan` with a `craft:` prefix. The steps below use the Craft 4 and 5 names; on Craft 6, use these instead:

- `php craft up` → `php artisan craft:up`
- `php craft install` → `php artisan craft:install`, whose options are camelCase: `--siteName` and `--siteUrl` instead of `--site-name` and `--site-url`
- `php craft project-config/apply`, `project-config/diff` and `project-config/write` → `php artisan craft:project-config:apply`, `craft:project-config:diff` and `craft:project-config:write`
- `php craft migrate/all` → `php artisan craft:migrate:all`
- `php craft db/backup` and `db/restore` → `php artisan craft:db:backup` and `craft:db:restore`

Check `composer.lock` for the installed `craftcms/cms` version before you start, and check `php artisan help <command>` or `php craft help <command>` when a command or option isn't listed here.

## Updating Craft and plugins

The goal is a commit with `composer.json`, `composer.lock` and the `config/project/` changes that Craft's own migrations produce, so deploys can run `php craft up` and get the same result. `php craft up` runs pending migrations and then writes their project config changes to the YAML files, but only when the database and the YAML agreed before the update. Every step below protects that starting state.

### 1. Start from a database that matches the committed project config

Before changing any package, you need a database on the **current** versions, with `php craft project-config/diff` reporting `No pending project config YAML changes.` Use the first that is available:

1. The developer's local database, or a backup of production restored with `php craft db/restore <file>`. This is the best choice: the migrations then run against real content.
2. A fresh install, when no database exists (for example in a sandbox or CI). Install the **old** lock file first: `composer install`, then `php craft install --interactive=0 --email=... --username=... --password=... --site-name=... --site-url=... --language=...`, which installs from the committed project config. Installing after `composer update` fails with `Craft CMS is Composer-installed with schema version X, but project.yaml expects Y.`

After a fresh install, run `git status config/project`. Plugins that listen for section, entry type or field saves can write their default settings back into project config while the install creates those items, so the install leaves YAML changes no one made. Throw them away and apply the committed config to the database:

```sh
git checkout config/project
php craft project-config/apply
php craft project-config/diff   # must report no pending changes
```

Run `project-config/apply` without `--force`. `--force` re-saves every section and entry type, which fires those plugin listeners again and rewrites the same settings.

Check that Craft can write the YAML in this environment. Otherwise `craft up` migrates the database and leaves `config/project/` unchanged:

- `allowAdminChanges` must be true in general config. Craft 5 and 6 make project config read-only when it's false, and `craft up` then skips the YAML write.
- `writeYamlAutomatically` must be on. Craft turns it off when `CRAFT_EPHEMERAL` is true, and `config/app.php` can override the `projectConfig` component to turn it off.

Back up the database now with `php craft db/backup`, and note the file it writes. That backup is the way back if the update goes wrong. Don't count on `craft up` for it: it skips its own backup when `backupOnUpdate` is false, or when `--noBackup` is passed.

Leave `config/project/` alone from here until `craft up` writes it. Reverting it between the install and the update puts the YAML out of step with the database, and `craft up` then refuses to write it.

### 2. Update the packages

Run `composer update`, or `composer update <package> -W` for one package. Commit nothing yet.

Composer blocks package versions affected by a security advisory, which can stop the whole update with `found <package>[...] but these were not loaded, because they are affected by security advisories`. Then:

- Run `composer audit --locked` to see each advisory and its affected version range.
- When a fixed version exists within the current constraint, the update picks it up.
- When the only fixed versions are a new major, raise the constraint with `composer require "<package>:^<version>" --no-update`, then update. Read that package's changelog and upgrade notes for breaking changes, and tell the developer you raised a major version and why.
- Don't add the advisory to `policy.advisories.ignore-id` or turn the policy off unless the developer asks.

### 3. Run `craft up`

Run `php craft up --interactive=0`. It applies Craft's, plugins' and content migrations, and writes the resulting project config changes to `config/project/`.

If it ends with `Your project config files were created for different versions of Craft and/or plugins than what's currently installed`, the database and the YAML didn't match before the update, and the YAML is unchanged. If it migrated without changing `config/project/`, check the settings in step 1. Don't fill the gap with `php craft project-config/write`: it writes whatever is in the database, including any drift from step 1.

To retry, put the database, packages and files back to where step 1 left them. Resetting the files alone leaves a database that is already migrated, and those migrations won't run again:

```sh
git checkout composer.json composer.lock config/project
composer install
php craft db/restore <backup from step 1>
php craft project-config/diff   # must report no pending changes
```

On a disposable database, you can drop and recreate it and repeat step 1 instead of restoring.

### 4. Review the project config diff

Read every change in `git diff config/project`. Expect:

- `schemaVersion` changes in `project.yaml` for Craft and each updated plugin, and a new `dateModified`.
- Changes that a migration in the output explains, such as a new setting with its default, or settings moving between files when a plugin's major version restructures its config.

A change to a setting that no migration explains, such as a plugin's settings resetting to defaults or a feature turning on, means the process went wrong, usually in step 1. Find the code that wrote it (search the plugin's `src/` for `savePluginSettings` and for `Event::on` listeners on section, entry type or field saves) and fix the process. Don't commit it, and don't hand-edit the YAML to hide it.

### 5. Verify and commit

- `php craft migrate/all --interactive=0` reports `No new migrations found`.
- `php craft project-config/diff` reports `No pending project config YAML changes.`
- `composer audit` reports no advisories, or the developer knows about the ones left.

Commit `composer.json`, `composer.lock` and `config/project/` together. In the report, list the main version changes, any constraint you raised and why, the migrations that ran, and the project config changes. If the migrations ran on a fresh install instead of real content, say so: they first run against real data when the update deploys.

## Gotchas

- In Craft 4 and 5, the starter project's `bootstrap.php` loads `.env` with `Dotenv::createUnsafeMutable()`, so values in `.env` override variables set on the command line: `CRAFT_DB_DATABASE=other php craft ...` still uses the database named in `.env`. To switch databases, edit `.env`. Craft 6 loads `.env` the Laravel way, where variables already set in the environment win.
- Installing Craft from project config also installs every plugin in it, so plugin install hooks run against a site whose sections and fields are still being created.
