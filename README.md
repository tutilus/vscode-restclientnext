# REST Client Next

> [!IMPORTANT]
> **This project is archived and no longer maintained.**
> Development continues in [**vscode-restclient/vscode-restclient**](https://github.com/vscode-restclient/vscode-restclient), published as **REST Client CE** ([VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=vscode-restclient.restclient) · [Open VSX](https://open-vsx.org/extension/vscode-restclient/restclient) · [Documentation](https://vscode-restclient.github.io/vscode-restclient/)).

> The [vscode-restclient organisation](https://github.com/vscode-restclient) now maintains REST Client with the same goal: the same `.http` format, the same lightweight approach, the same MIT license. I now contribute there.

[![VS Code Marketplace](https://img.shields.io/vscode-marketplace/v/tutilus.rest-client-next?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=tutilus.rest-client-next) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

REST Client Next lets you send HTTP requests and view responses directly
inside VS Code --- no external tools required.

REST Client Next continues the maintenance of the popular [REST Client](https://github.com/Huachao/vscode-restclient) extension for Visual Studio Code, originally created by [Huachao](https://github.com/Huachao). This project focuses on keeping dependencies up to date while preserving compatibility and ensuring a seamless experience for existing users. 

------------------------------------------------------------------------

## Table of contents

- [REST Client Next](#rest-client-next)
  - [Table of contents](#table-of-contents)
  - [Features](#features)
  - [Elementary example](#elementary-example)
  - [Installation](#installation)
  - [Documentation](#documentation)
  - [Basic Example with variables](#basic-example-with-variables)
  - [Why REST Client Next?](#why-rest-client-next)
  - [Build \& Run locally](#build--run-locally)
  - [License](#license)
  - [Change Log](#change-log)
  - [Credits](#credits)
  - [Special Thanks](#special-thanks)
  - [Feedback](#feedback)

------------------------------------------------------------------------

## Features

-   Send HTTP requests from `.http` and `.rest` files
-   Environment variables support
-   Authentication:
    -   Basic
    -   Digest
    -   AWS Signature v4
    -   AWS Cognito
    -   ~~Azure AD v1~~ (deprecated since 2023, use v2) -- REMOVED
    -   Azure AD v2
    -   OIDC
-   GraphQL requests
-   cURL import
-   Code snippet generation
-   Cookie persistence
-   Proxy support
-   Request history
-   SSL client certificates

## Elementary example

Create a file named `test.http`:

``` http
GET https://httpbin.org/get
Authorization: Basic user:password
```

Click **Send Request** above the request line.

------------------------------------------------------------------------

## Installation

Install from the VS Code Marketplace\
Search for: **REST Client Next**

------------------------------------------------------------------------

## Documentation

Full documentation is available in [tutilus.github.io](https://tutilus.github.io/vscode-restclientnext/) github page.

------------------------------------------------------------------------

## Basic Example with variables

``` http
```http
@baseUrl = https://example.com
###

GET {{baseUrl}}/comments/1 HTTP/1.1

###

GET {{baseUrl}}/topics/1 HTTP/1.1

###

POST {{baseUrl}}/comments HTTP/1.1
content-type: application/json

{
    "name": "sample",
    "time": "Wed, 21 Oct 2015 18:27:50 GMT"
}
```
```

------------------------------------------------------------------------

## Basic Authentication Example

``` http
GET https://httpbin.org/basic-auth/user/pass
Authorization: Basic user pass
```

------------------------------------------------------------------------

## Why REST Client Next?

Mainly because I use REST Client.
There is already excellent forks especially one called [http-yac](https://github.com/anweber/vscode-httpyac), but my goal with REST Client Next is to preserve the original behaviour of REST Client and continue using its lightweight approach. So, meaning:

- Updated dependencies
- Modern TypeScript support
- Compatible with latest VS Code versions
- Fix the main issues
- Probably add functionalities as long as the compatibility is preserved

------------------------------------------------------------------------

## Build & Run locally

To build and run the extension locally for development:

```bash
npm install
# build once
npm run compile
# or watch for changes during development
npm run watch
```

To package a production build:

```bash
npm run package
```

------------------------------------------------------------------------

## License
[MIT License](LICENSE)

## Change Log
See CHANGELOG [here](CHANGELOG.md)

## Credits

This project includes contributions originally made to the upstream repository:

| Pull Request                                                         | Title            | Version |
|----------------------------------------------------------------------|------------------|---------|
| [PR #1422](https://github.com/Huachao/vscode-restclient/pull/1422) | feat: Add new @set metadata directive | 1.3.0 |
| [PR #1388](https://github.com/Huachao/vscode-restclient/pull/1388) | feat: Implement "Run All Requests Sequentially" command | V1.3.0 |
| [PR #1104](https://github.com/Huachao/vscode-restclient/pull/1104) | Chore: CORS comment | V1.3.0 |
| [PR #¹#1356](https://github.com/Huachao/vscode-restclient/pull/1356) | Chore: README Graphql syntax | V1.3.0 |
| [PR #1380](https://github.com/Huachao/vscode-restclient/pull/1380) | Chore: Fix typos | V1.2.0  |
| [PR #1381](https://github.com/Huachao/vscode-restclient/pull/1381) | Chore: Update uuid from v4 to v13 | V1.2.0 |

## Special Thanks
All the amazing [contributors](https://github.com/tutilus/vscode-restclientnext/graphs/contributors)❤️

## Feedback
Please provide feedback through the [GitHub Issue](https://github.com/tutilus/vscode-restclientnext/issues) system, or fork the repository and submit PR.
