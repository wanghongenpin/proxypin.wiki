**ProxyPin supports environment variables (similar to Postman / Reqable / Proxyman). Define named environments in one place and reference variables from Rewrite rules, Request Map, Breakpoints and Scripts.**

---

## Quick start

1. Click the **globe icon** at the top-right of the toolbar → **Manage Environments…**
2. Add variables under **Global** or create your own environments (Dev / Staging / Prod / …).
3. Anywhere you can type text in a rule, use `{{name}}` to reference a variable.
4. Switch the active environment from the same globe icon dropdown.

## Environment model

| Layer | Behavior |
|---|---|
| **Global** | Always present, always applied. Values here are the fallback. |
| **Named environments** | Optional. Only one can be *active* at a time. |
| **Active environment** | Overrides Global for any variable with the same name. |
| **No environment** | Only Global variables take effect. |

Resolution order when a rule contains `{{name}}`:

```
active env  →  global  →  keep {{name}} literal (so you notice typos)
```

Each variable has a checkbox — disabling it makes ProxyPin treat it as undefined without deleting it.

## Where variables are applied

| Feature | Fields that render `{{var}}` |
|---|---|
| **Request Rewrite** — Modify | body / header value / query param value / path / redirect URL |
| **Request Rewrite** — Replace | body / header value / query param value |
| **Request Map** — Local mock | mock body / header values / body file path |
| **Request Map** — Script | via `context.env` |
| **Breakpoint** — Modify request | URI / header values / body (when text-decodable) |
| **Breakpoint** — Modify response | header values / body (when text-decodable) |
| **Script** | via `context.env` (read & write) |

### Not rendered

- **Match patterns** (rewrite match key, block/breakpoint URL patterns) are **not** rendered — mixing regex metacharacters with `{{...}}` makes intent ambiguous. If you need variables in match patterns, ask in an issue.
- Binary body bytes in Breakpoint are only rendered when the payload can be decoded as text; binary payloads pass through untouched.

## Reference syntax

```
{{name}}
```

Rules:
- Names may contain letters, digits, `_`, `.`, `-`.
- Whitespace inside braces is tolerated: `{{ name }}` works.
- **One level of expansion** — a variable whose value contains `{{other}}` is NOT recursively resolved. This is intentional to keep behavior predictable.
- Undefined names are left as-is (`{{typo}}` remains in the output) so you can spot typos.

### Interaction with regex backreferences

Rewrite's `$1` backreference and `{{var}}` are independent. Variables are expanded first, then the resulting string is used as the replacement (which may contain `$1`). So this works:

```
Match:   "userId":"(\d+)"
Replace: "userId":"{{prefix}}_$1"
```

### Interaction with wildcard `*` in redirects

For redirect rules, the wildcard `*` is expanded **first**, then variables. That way a variable value containing `*` won't be mistaken for a wildcard slot.

## Using variables in Scripts

The active variables (Global merged with active env) are exposed on `context.env`:

```javascript
async function onRequest(context, request) {
  // Read
  request.headers['Authorization'] = 'Bearer ' + context.env.token;

  // Conditional based on env
  if (context.env.debug === 'true') {
    request.headers['X-Debug'] = '1';
  }
  return request;
}

async function onResponse(context, request, response) {
  // Write: persist token extracted from response
  const body = JSON.parse(response.body);
  context.env.token = body.access_token;
  context.env.userId = String(body.user.id);

  // Delete
  delete context.env.tempFlag;
  return response;
}
```

### Write semantics

- **Prefers the active environment.** If no environment is active, writes go to Global.
- Overwriting a variable that only exists in Global creates an override in the active env; Global is not modified.
- Changes persist to disk immediately after the script runs.
- `null` / `undefined` / `delete` on a key removes it.

## Toolbar switcher

The globe icon in the toolbar shows:
- **Grey `public_off`** — no environment active (Global only)
- **`public` icon + environment name** — a named environment is active

Click to switch environments or open the manager.

## Persistence

Environment definitions are stored as JSON at:

- **macOS / Linux**: `~/Library/Application Support/ProxyPin/environments.json` (or platform equivalent)
- **Windows**: `%APPDATA%/ProxyPin/environments.json`
- **Android / iOS**: application support directory

The file is written on save (or after a script write). Losing the file means losing your variables — back it up if you rely on it heavily.

## Tips & pitfalls

- **Case sensitive**: `{{token}}` ≠ `{{Token}}`.
- **Value type is always string**. Even numbers from JSON must be stored/read as strings (`context.env.userId = String(...)`).
- **Undefined leaves the literal in place** — if you see `{{name}}` in a captured request, the variable was either disabled or never defined.
- **Global vs active order matters** for overrides. If a value seems stale, check both layers.
- **Match patterns don't render** — this is intentional. Use variables only in the *output* of a rule.
