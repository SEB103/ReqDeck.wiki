# Import and Export

## cURL

### Import

*File → Import cURL…* takes a `curl` command, for example one copied from the browser's
developer tools (*Copy as cURL*). The dialog checks the command while you type and shows
what it will create.

Supported, among others:

- method and URL;
- headers;
- data and form fields;
- form data with files (`-F`);
- a file as the body (`--data-binary @file`, `-T`);
- user and password.

### Export

*Request → Copy as cURL* copies the current request as a command for a terminal. It adds
`-L` and `-m` so that the command follows redirects and stops after the same timeout as
ReqDeck does.

## Collections from other tools

*File → Import Collection…* reads these formats, as JSON or YAML where the format allows
it:

| Source | Formats |
|---|---|
| Postman | collections v2.1, and environments |
| Insomnia | exports v4 |
| OpenAPI | OpenAPI 3 documents |

What happens:

1. ReqDeck reads the file and shows a **report** before anything changes: what will be
   created, and what does not carry over.
2. After you confirm, the content goes into a **new folder** of the current workspace;
   environments are added as environments.
3. Folders, requests, headers, bodies, auth settings (OAuth 2.0 included), and variables
   are brought along where ReqDeck has an equivalent.

**Nothing in an imported file is run.** Pre-request scripts, tests, and other code from
Postman or Insomnia are not executed. They are listed in the report as not carried over,
because ReqDeck has no scripts at all.

### Coming from Postman

The beginner guide (*Help → Beginner Guide*) has a chapter *Coming from Postman*.
In short:

- a Postman collection becomes a folder in a ReqDeck workspace;
- environments and the `{{variable}}` syntax work the same way;
- for passing a value from one answer to the next request, ReqDeck has
  `{{response(…)}}` instead of scripts (see [[Variables and Environments]]).

## Files in imported requests

A request that uploads a file names the file by its path. When such a path came from a
file or an import rather than from **Browse…**, ReqDeck asks before the first upload of that
file to that server. It shows the path and the server. A relative path means a file next to
the workspace. See [[Security and Privacy]].
