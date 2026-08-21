**Define variables once, reference them as `{{name}}` in rules and scripts. Switch environments (Dev / Staging / Prod / …) with one click.**

---

## Quick start

1. Click the **globe icon** at the top-right of the toolbar → **Manage Environments…**
2. Add variables under **Global**, or create named environments.
3. Reference variables anywhere with `{{name}}`.
4. Switch the active environment from the same globe icon dropdown.

## Model

| Layer | Behavior |
|---|---|
| **Global** | Always applied. Fallback values. |
| **Named environments** | Optional. One can be *active* at a time. |
| **Active env** | Overrides Global for same-name keys. |
| **No environment** | Only Global applies. |

Resolution: `active → global → keep {{name}} literal`.

Each variable has a checkbox — disable = treated as undefined without deleting.

## Where variables apply

| Feature | Rendered fields |
|---|---|
| Rewrite — Modify | body / header value / query value / path / redirect URL |
| Rewrite — Replace | body / header value / query value |
| Request Map — Local mock | mock body / header values / body file path |
| Request Map — Script | `context.env` |
| Breakpoint — Request | URI / header values / body (if text) |
| Breakpoint — Response | header values / body (if text) |
| Script | `context.env` (read & write) |

**Not rendered:** rule match patterns (regex + `{{...}}` mixing is ambiguous). Use variables in a rule's *output*, not its match.

## Syntax

- `{{name}}` — letters, digits, `_`, `.`, `-`
- Whitespace inside braces is tolerated: `{{ name }}`
- **One level only**. A variable value containing `{{other}}` is not recursively resolved.
- Undefined names are kept as-is so typos surface.

Rewrite `$1` backreference and `{{var}}` work together — variables render first, then the result is used as the replacement:

```
Match:   "userId":"(\d+)"
Replace: "userId":"{{prefix}}_$1"
```

For redirects, wildcard `*` expands first, then variables — so a variable value containing `*` isn't mistaken for a wildcard slot.

## Built-in dynamic variables

In addition to user-defined variables, Proxypin ships with a small set of built-in dynamic values. They use the `$` prefix inside `{{}}`, e.g. `{{$date}}`. They are evaluated **per request** — timestamps and IDs differ between calls.

| Token | Output | Example |
|---|---|---|
| `{{$date}}` | Current date (local) | `2026-08-22` |
| `{{$datetime}}` | Current date + time (local) | `2026-08-22 14:30:15` |
| `{{$timestamp}}` | Unix seconds | `1755841815` |
| `{{$timestampMs}}` | Unix milliseconds | `1755841815123` |
| `{{$guid}}` | RFC 4122 v4 UUID | `f47ac10b-58cc-4372-a567-0e02b2c3d479` |
| `{{$uuid}}` | Alias of `{{$guid}}` | (same) |
| `{{$randomString}}` | 8-char alphanumeric | `aB3xY9pQ` |
| `{{$randomInt}}` | Integer in `[0, 1000000)` | `423871` |

In the **Manage Environments…** dialog, each value field has a `</>` icon that opens a built-in picker — selecting an entry inserts the token at the cursor. The top of the dialog also lists every built-in as a quick reference.

Disabling environment variables from the toolbar stops **all** `{{…}}` substitution, including built-ins.

**Why `$` is reserved:** user variables cannot start with `$`, so built-ins can never be shadowed. Resolution order: `$name` → built-in; otherwise → user env (active → global) → keep `{{name}}` literal.

## In scripts

```javascript
async function onRequest(context, request) {
  request.headers['Authorization'] = 'Bearer ' + context.env.token;
  return request;
}

async function onResponse(context, request, response) {
  // Write back — persisted to disk
  const body = JSON.parse(response.body);
  context.env.token = body.access_token;

  // Delete
  delete context.env.tempFlag;
  return response;
}
```

**Write semantics:** writes go to the active env; if none is active, they go to Global. Overwriting a Global-only key creates an override in the active env (Global unchanged). `null` / `undefined` / `delete` removes the key.

## Tips

- Case sensitive: `{{token}}` ≠ `{{Token}}`
- Values are always strings
- `{{name}}` left in a captured request = variable was disabled or undefined
- Definitions are stored in `environments.json` under the app support directory — back up if you rely on them
