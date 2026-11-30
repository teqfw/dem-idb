# Browser quick start

Create a host with Node.js and npm for installation and Python 3 for the local
HTTP server. The application itself runs in a browser with IndexedDB.

```sh
mkdir dem-browser && cd dem-browser
npm init -y
npm install @teqfw/dem @teqfw/dem-idb @teqfw/di
```

Save the following as `index.html`. From this directory run
`python3 -m http.server 8000 --bind 127.0.0.1` and open
`http://127.0.0.1:8000/`. The page displays `Ada` after creating and reading a
record. Serve the `node_modules` paths only for local development; production
hosts own module delivery and access policy.

```html
<!doctype html>
<meta charset="utf-8">
<output id="result">Loading…</output>
<script type="module">
import Container from '/node_modules/@teqfw/di/dist/esm.js';

const container = new Container({namespaces: [
    {prefix: 'TeqFw_Dem_', target: location.origin + '/node_modules/@teqfw/dem/src', defaultExt: '.mjs'},
    {prefix: 'TeqFw_Dem_IDb_', target: location.origin + '/node_modules/@teqfw/dem-idb/src', defaultExt: '.mjs'},
]});
(await container.get('TeqFw_Dem_Registry$')).finalize();
const compiler = await container.get('TeqFw_Dem_Compile$');
const {model} = await compiler.exec({schemas: [{
    packageName: '@example/app', filename: 'schema.json',
    document: {$format: 2, $namespace: '/app/', user: {attributes: [
        {name: 'id', type: {name: 'identity'}, generation: true},
        {name: 'name', type: {name: 'text'}},
    ]}},
}]});
const adapter = await container.get('TeqFw_Dem_IDb_Adapter$');
const backend = await adapter.open({model, name: 'dem-example'});
try {
    await backend.createSchema();
    const users = await backend.get({path: '/app/user'});
    const {record} = await users.create({record: {name: 'Ada'}});
    const result = await users.read({key: {kind: 'primary', values: {id: record.id}}});
    document.querySelector('#result').textContent = result.record.name;
} finally {
    await backend.close();
}
</script>
```

The browser retains the database between visits. A host owns initialization,
storage lifetime and upgrades; see [integration](integration.md).
