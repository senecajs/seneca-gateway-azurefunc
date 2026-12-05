![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/gateway-azure

[![npm version](https://img.shields.io/npm/v/@seneca/gateway-azure.svg)](https://npmjs.com/package/@seneca/gateway-azure)
[![build](https://github.com/senecajs/seneca-gateway-azurefunc/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-gateway-azurefunc/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-gateway-azurefunc/badge.svg)](https://snyk.io/test/github/senecajs/seneca-gateway-azurefunc)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

Handle incoming messages within Azure Functions.

## Install

```sh
npm install seneca@^4 @seneca/gateway @seneca/gateway-azure
```

Version 0.1 needs Seneca 4 and Node.js 24 or later. For Seneca 3, use
`@seneca/gateway-azure@0.0.4`.

## Quick Example

```js
require('seneca')()
  .use('@seneca/gateway')
  .use('@seneca/gateway-azure')
```

## More Examples

See [test/](test/) for more usage examples.

## Motivation

A [Seneca.js](http://senecajs.org) plugin.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-gateway-azurefunc/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

See [source](https://github.com/senecajs/seneca-gateway-azurefunc) for API details.

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

### Running tests

The tests run on the Node.js test runner (`node:test`) with
`node:assert/strict`, on Node.js 24 or later (`.nvmrc` selects 24):

```sh
npm install
npm test
```

The tests are TypeScript. `npm test` compiles them with `src/` into
`dist-test/` with `tsc -p test`, runs them and prints a coverage report
of `src/`. Run the tests whose names match a pattern with
`TEST_PATTERN='webhooks' npm run test-some`.

## Background

Part of the [Senecajs org](https://github.com/senecajs/).
