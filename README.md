![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/stytch-provider

[![npm version](https://img.shields.io/npm/v/@seneca/stytch-provider.svg)](https://npmjs.com/package/@seneca/stytch-provider)
[![build](https://github.com/senecajs/seneca-stytch-provider/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-stytch-provider/actions/workflows/build.yml)
[![Coverage Status](https://coveralls.io/repos/github/senecajs/seneca-stytch-provider/badge.svg?branch=main)](https://coveralls.io/github/senecajs/seneca-stytch-provider?branch=main)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-stytch-provider/badge.svg)](https://snyk.io/test/github/senecajs/seneca-stytch-provider)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

Provides access to the [Stytch](https://stytch.com/) API using the Seneca *provider* convention. Stytch API entities are represented as Seneca entities so that they can be accessed using the Seneca entity API and messages.

See [seneca-entity](https://github.com/senecajs/seneca-entity) and the [Seneca Data Entities Tutorial](https://senecajs.org/docs/tutorials/understanding-data-entities.html) for more details on the Seneca entity API.

## Install

```sh
npm install @seneca/stytch-provider @seneca/env seneca-entity @seneca/provider seneca-promisify
```

## Quick Example

```js
// Setup - get the key value (<SECRET>) separately from a vault or
// environment variable.
const seneca = Seneca({ legacy: false })
  .test()
  .use('promisify')
  .use('entity')
  .use('env', {
    var: {
      $STYTCH_PROJECTID: String,
      $STYTCH_SECRET: String,
    }
  })
  .use('provider', {
    provider: {
      stytch: {
        keys: {
          project_id: { value: '$STYTCH_PROJECTID' },
          secret: { value: '$STYTCH_SECRET' },
        }
      }
    }
  })
  .use('stytch-provider')

await seneca.ready()
```

## More Examples

See [test/](test/) for more usage examples.

## How-to

### How to get API credentials

1. Create a [Stytch account](https://stytch.com/dashboard)
2. Go to **API Keys** in your project dashboard
3. Copy your **Project ID** and **Secret** 
4. Store them securely in environment variables:

```sh
export STYTCH_PROJECTID=project-live-...
export STYTCH_SECRET=secret-live-...
```

### How to run tests

```sh
npm run test
```

## Motivation

Provides access to the Stytch authentication API so that user and session data can be queried using the standard Seneca entity API, without writing bespoke Stytch client code.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-stytch-provider/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

### Options

*None.*

### Action Patterns

* [`"role":"entity","base":"stytch","cmd":"list","name":"session","zone":"provider"`](#-roleentitybasestytchcmdlistnamesessionzoneprovider-)
* [`"role":"entity","base":"stytch","cmd":"list","name":"user","zone":"provider"`](#-roleentitybasestytchcmdlistnameuserzoneprovider-)
* [`"role":"entity","base":"stytch","cmd":"load","name":"user","zone":"provider"`](#-roleentitybasestytchcmdloadnameuserzoneprovider-)
* [`"role":"entity","base":"stytch","cmd":"remove","name":"user","zone":"provider"`](#-roleentitybasestytchcmdremovenameuserzoneprovider-)
* [`"role":"entity","base":"stytch","cmd":"save","name":"user","zone":"provider"`](#-roleentitybasestytchcmdsavenameuserzoneprovider-)
* [`"sys":"provider","get":"info","provider":"stytch"`](#-sysprovidergetinfoproviderstytch-)

### Action Descriptions

#### &laquo; `"role":"entity","base":"stytch","cmd":"list","name":"session","zone":"provider"` &raquo;

List active Stytch sessions.

----------

#### &laquo; `"role":"entity","base":"stytch","cmd":"list","name":"user","zone":"provider"` &raquo;

List Stytch users.

----------

#### &laquo; `"role":"entity","base":"stytch","cmd":"load","name":"user","zone":"provider"` &raquo;

Load a Stytch user by ID.

----------

#### &laquo; `"role":"entity","base":"stytch","cmd":"remove","name":"user","zone":"provider"` &raquo;

Remove a Stytch user.

----------

#### &laquo; `"role":"entity","base":"stytch","cmd":"save","name":"user","zone":"provider"` &raquo;

Update or save a Stytch user.

----------

#### &laquo; `"sys":"provider","get":"info","provider":"stytch"` &raquo;

Get information about the Stytch SDK.

----------

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

## Background

Part of the [Senecajs org](https://github.com/senecajs/). Uses the [Stytch](https://stytch.com/) authentication API.
