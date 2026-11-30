# @teqfw/dem-idb

<img src="skills/teqfw-dem-idb/assets/teqfw.png" alt="TeqFW" width="64">

[![npm version](https://img.shields.io/npm/v/@teqfw/dem-idb)](https://www.npmjs.com/package/@teqfw/dem-idb)
[![CI](https://github.com/teqfw/dem-idb/actions/workflows/verify.yml/badge.svg)](https://github.com/teqfw/dem-idb/actions/workflows/verify.yml)
[![License](https://img.shields.io/npm/l/@teqfw/dem-idb)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-included-blue)](skills/teqfw-dem-idb/SKILL.md)

> **Human-governed. Agent-built. Agent-ready.**

Persist TeqFW DEM models in browser IndexedDB while application code uses portable entity repositories.

## Why use it

The adapter maps logical entities to object stores and provides CRUD, list and atomic batches. Hosts control model composition, initialization and browser storage lifecycle.

## Getting started

Install DEM, its DI peer and the browser adapter:

```sh
npm install @teqfw/dem @teqfw/dem-idb @teqfw/di
```

Serve the ESM modules and register `TeqFw_Dem_` and `TeqFw_Dem_IDb_` namespace roots in a browser Container. With that `container`, compile a model and store a record:

```js
const registry = await container.get('TeqFw_Dem_Registry$');
registry.finalize();
const compiler = await container.get('TeqFw_Dem_Compile$');
const {model} = await compiler.exec({schemas: [{
    packageName: '@example/app',
    filename: 'dem-schema.json',
    document: {
        $format: 2,
        $namespace: '/app/',
        user: {attributes: [
            {name: 'id', type: {name: 'identity'}, generation: true},
            {name: 'name', type: {name: 'text'}},
        ]},
    },
}]});
const adapter = await container.get('TeqFw_Dem_IDb_Adapter$');
const backend = await adapter.open({model, name: 'example-app'});
await backend.createSchema(); // Explicit creation or model update; retains records.
const users = await backend.get({path: '/app/user'});
const {record} = await users.create({record: {name: 'Ada'}});
const key = {kind: 'primary', values: {id: record.id}};
await users.read({key});
await users.update({key, changes: {name: 'Ada Lovelace'}});
const {records} = await users.list({selection: {limit: 20}});
await users.delete({key});
await backend.close();
```

## Agent Skill

The package includes the version-matched [teqfw-dem-idb skill](skills/teqfw-dem-idb/SKILL.md).
A host can mount it in its agent catalog:

```sh
mkdir -p .agents/skills
ln -s ../../node_modules/@teqfw/dem-idb/skills/teqfw-dem-idb .agents/skills/teqfw-dem-idb
```

A global skill is another option. Installation does not activate skills automatically.

## Scope and limitations

The host serves browser modules and owns migration, backups and synchronization. DEM-owned history entities are not supported. Browser storage can be cleared or evicted; Firefox, Safari and workers have not been verified. See the skill for capabilities and schema evolution.

## Part of Tequila Framework

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and
evolving modular web applications with AI coding agents under human direction.
Alex Gusev created and governs the platform; Codex agents write and maintain its
code under his direction. Package Agent Skills give coding agents version-matched
guidance; deployed applications do not require an agent to run.

[TeqFW website](https://teqfw.com/) · [TeqFW packages](https://github.com/teqfw) ·
[ADSM](https://leanpub.com/adsm-en) ·
[Platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) ·
[Alex Gusev](https://wiredgeese.com/) · [GitHub](https://github.com/flancer64)

## License

[Apache License 2.0](LICENSE).
