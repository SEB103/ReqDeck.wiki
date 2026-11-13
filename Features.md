# Features

This page lists what ReqDeck 1.0.0 can do. Each item links to a page with details where
one exists.

## Requests

- Any HTTP method, a URL with `{{variables}}`, query parameters, and headers in editable
  tables. Repeated header names are allowed.
- Bodies:
  - **raw** text as JSON, XML, or plain text;
  - **form URL-encoded** fields;
  - **form data** (multipart) with text fields and files;
  - a **whole file** as the body.

  Files are streamed from disk, so large uploads work.
- A transfer timeout per request (30 seconds by default), and cancelling a running request.
- Redirects are followed by ReqDeck itself, never from `https` to `http`. Credentials are
  dropped when a redirect leaves the original server.
- Requests use the proxy configured in Windows, except requests to this computer.
- **Tabs:** a click in the tree shows a request in a preview tab; a double click, an
  edit, or a send keeps the tab. Each tab keeps its own last response, and requests in
  different tabs run at the same time. Tabs come back when the workspace is opened
  again, and *Settings → Show tabs* turns them off.

![Request body editor](images/body.png)

## Collections and folders

- A workspace holds a tree of folders and requests: create, rename, duplicate, delete,
  sort a folder A–Z, and select several items with Ctrl and Shift.
- The tree works with the keyboard.
- Folders pass their **authorization** and **variables** to the requests inside them.
  A request whose auth is *Inherit from folder* uses the nearest folder that sets one.
- **Ctrl+K** finds a request by name or a menu command by its title.

See [[Workspaces and Data]].

## Environments and variables

- Environments with named variables, and a selector in the top bar.
- `{{name}}` works in the URL, the tables, the auth fields, and the body.
- After `{{` a list of variable names is offered.
- A name without a value is marked red. On Send, ReqDeck asks for the missing values,
  for this send only or to keep as a secret variable.
- Variables marked **Secret** are kept out of the workspace file and encrypted for the
  Windows user.
- **Chaining:** `{{response("Login", "$.token")}}` inserts a value from the last answer
  of another request.

See [[Variables and Environments]].

## Authentication

- Basic, Bearer token, and API key (in a header or in the query).
- OAuth 2.0:
  - **Authorization Code with PKCE**, through your browser and a local callback;
  - **Client Credentials**.

  Tokens are renewed or fetched by themselves where no login is needed, kept encrypted
  apart from the workspace, and can be reset.
- A password or token typed into an auth field can be moved into a secret variable with
  one click.

See [[Authentication]].

## Responses

- Status with its name, time, size, and headers.
- **Pretty** or raw body, with JSON and XML highlighting and line numbers.
- **Ctrl+F** search with a count of matches, and F3 / Shift+F3 to move between them.
- A **JSONPath filter** above a JSON response, for example `$[*].id`. No scripts are run.
- **Save to file** writes the body as received, unpacked when it came compressed.
- Large responses are kept on disk instead of in memory. They are shown in part and saved
  whole.
- **Sent tab:** each request as it went out, one block per redirect hop: method, URL,
  headers, and body size. Passwords, tokens, cookie values, and API keys are masked.
- An untrusted server certificate can be accepted for one request. The response shows a
  warning, and the log records it.

![Response view](images/response.png)

## Cookies

- Cookies a server sets are kept per workspace and sent back to it, redirects included.
- *Request → Cookies…* shows, edits, and deletes them; a workspace can turn cookies off.
- A `Cookie` header typed into a request wins over the stored cookies.
- Persistent cookies are saved encrypted for the Windows user. Session cookies are never
  written to disk.

## History

- Every sent request is kept in a searchable history (the last 200), across restarts.
- An entry can be opened as a new request.
- Values of fields whose names mark a credential are removed before saving.

![History pane](images/history.png)

## Import and export

- **cURL** import with a live check of the command, and *Copy as cURL*.
- *File → Import Collection…* reads:
  - Postman collections (v2.1) and environments;
  - Insomnia exports (v4);
  - OpenAPI 3 documents, as JSON or YAML.

  Before anything is added, ReqDeck lists what does not carry over. Nothing in an imported
  file is run.

See [[Import and Export]].

## Help

- **F1** over any control, or in the field being typed in, explains it in English or
  Russian. The help also works inside dialogs.
- A **beginner guide** as a PDF in English and Russian, from the Help menu.
- A light and a dark theme.

![F1 help panel](images/help.png)

## Updates

- *Help → Check for Updates* asks the GitHub Releases API for the latest version.
- An installed copy updates through its Maintenance Tool; a portable copy opens the
  download page.
- The automatic check at start is **off** until you turn it on in Settings.
