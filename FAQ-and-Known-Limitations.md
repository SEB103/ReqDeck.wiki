# FAQ and Known Limitations

## Frequently asked questions

**Do I need an account?**
No. Every function works without signing in anywhere.

**Does ReqDeck send anything about me anywhere?**
No. There is no telemetry. ReqDeck connects only to the servers your requests and logins
name, and to GitHub when you check for updates. See [[Security and Privacy]].

**Can I keep my workspace in Git?**
Yes. A `.reqdeck` file is plain JSON. Values of secret variables, cookies, and tokens are
not in it, so it can be committed. Values typed straight into auth fields *are* in it:
move them to secret variables first.

**Can I share a workspace with a colleague?**
Yes, send the file. Secret values stay on your computer; your colleague's ReqDeck asks for
them on the first send.

**Why does Windows warn when I run the installer?**
The installer is not code-signed yet, so SmartScreen does not know it. Choose
*More info → Run anyway*, or use the portable ZIP.

**Can ReqDeck run scripts, like Postman's pre-request scripts?**
No, on purpose. ReqDeck runs no code from workspaces or imports. For passing a value from
one answer to the next request, use `{{response("Request", "$.path")}}`
(see [[Variables and Environments]]).

**Is there a macOS or Linux version?**
No. ReqDeck 1.0 is built and tested only for Windows 10 and 11, 64-bit.

**Is the interface available in other languages?**
The interface is in English. F1 help and the beginner guide are in English and Russian.

**Where are my settings and history?**
See [Where data is stored](Installation#where-data-is-stored).

## Not included

These are outside the scope of ReqDeck 1.0:

- scripts, tests, and plugins;
- cloud sync and team accounts;
- mock servers;
- WebSocket, gRPC, and other protocols besides HTTP;
- a command-line runner.

## Known limitations in 1.0.0

- The **Sent** tab does not list a few headers that the network layer adds by itself,
  such as `Host` and `Accept-Encoding`.
- Values for `response()` live only until ReqDeck closes.
- If several requests have the same name, `response("Name", …)` takes the one whose answer
  came last.
- Saved tab layouts of workspaces that no longer exist are not cleaned up from the
  settings.
- Folder auth fields can use secret variables, but there is no *Move to a secret* hint for
  them.
- The beginner guide PDF shipped with 1.0.0 was built before the last features were
  finished. It lacks the chapter *Logging in and uploading* and does not describe
  cookies, form data with files, tabs, OAuth 2.0, the JSONPath filter, the Sent tab, or
  `response()`. The F1 help covers all of them. An updated guide is planned for the next
  patch release.

## Reporting a problem

Open an issue on <https://github.com/SEB103/ReqDeck/issues>. Include:

- the version from *Help → About*;
- whether you use the installed or the portable copy;
- the steps to reproduce.

Security problems go privately through
[security advisories](https://github.com/SEB103/ReqDeck/security/advisories/new).
