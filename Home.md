# ReqDeck

**ReqDeck** is a free desktop client for Windows to compose, send, and save HTTP and REST
requests. It keeps your work in one file on your computer, needs no account, and explains
every part of itself: point at anything and press **F1**.

![ReqDeck with the samples workspace: collection, request, and response](images/first-request.png)

| | |
|---|---|
| **Current version** | 1.0.0 (2026-11-13) — [download](https://github.com/SEB103/ReqDeck/releases/latest) |
| **Platform** | Windows 10 and 11, 64-bit |
| **License** | GNU GPL, version 3 or later (`GPL-3.0-or-later`) |
| **Built with** | Qt 6.11 (Qt Quick / QML, Qt Network), C++20, CMake, MSVC 2022 |

## What it is for

Developers and testers who work with web APIs need to send a request, look at the answer,
change one value, and send it again — many times a day. ReqDeck is a tool for exactly that:

- try an endpoint while writing or debugging a server;
- keep a collection of the requests a project needs, with environments such as
  *local*, *staging*, and *production*;
- log in with OAuth 2.0 or an API key and pass a token from one answer into the next request;
- bring over collections from Postman, Insomnia, or an OpenAPI document;
- see exactly what went over the wire, redirects included.

## Why another HTTP client

Many API clients have grown into cloud platforms that ask for an account, sync
workspaces to their servers, or collect usage data. ReqDeck stays a local tool and makes
a few firm promises:

- **No account.** Every function works without signing in anywhere.
- **Your data is one visible file** (`.reqdeck`, JSON) where you put it.
- **No telemetry.** ReqDeck connects only to the servers your requests and logins name,
  and to GitHub when you check for updates.
- **Secrets stay out of the workspace file**, encrypted for your Windows user account.
- **It shows what it really sent**, with credentials masked.
- **No ads, no banners, no panels you cannot close.**

Details: [[Security and Privacy]].

## Where to go next

| If you want to… | Read |
|---|---|
| see everything ReqDeck can do | [[Features]] |
| install it or use the portable version | [[Installation]] |
| send your first request | [[Getting Started]] |
| understand workspaces, environments, and variables | [[Workspaces and Data]], [[Variables and Environments]] |
| log in to an API | [[Authentication]] |
| move over from Postman, Insomnia, or cURL | [[Import and Export]] |
| work faster with the keyboard | [[Keyboard Shortcuts]] |
| know how it is built | [[Architecture]] |
| build it yourself or contribute | [[Building from Source]], [[Testing]], [[Release Process]] |
| check speed and memory | [[Performance]] |
| know the limits | [[FAQ and Known Limitations]] |

## Project links

- Source code: <https://github.com/SEB103/ReqDeck>
- Releases: <https://github.com/SEB103/ReqDeck/releases>
- Changelog: [`CHANGELOG.md`](https://github.com/SEB103/ReqDeck/blob/master/CHANGELOG.md)
- Security reports: [`SECURITY.md`](https://github.com/SEB103/ReqDeck/blob/master/SECURITY.md)
