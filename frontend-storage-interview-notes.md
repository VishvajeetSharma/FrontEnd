# Frontend Storage --- Complete Notes for React & JavaScript Interviews

> A practical guide to browser storage, application memory, caching,
> security, and interview questions.

## 1. What is frontend storage?

Frontend storage is any mechanism used by a web application to keep data
available on the client side.

Common reasons to store data:

-   Remember user preferences (theme, language, layout).
-   Preserve temporary form progress.
-   Keep data available across page reloads or offline sessions.
-   Cache static assets and API responses.
-   Maintain an authenticated user session.

Storage mechanisms differ in **lifetime, capacity, data format, access
method, scope, and security**.

## 2. Storage categories

### A. Browser persistence

1.  `localStorage`
2.  `sessionStorage`
3.  Cookies
4.  IndexedDB

### B. Browser caching

5.  Cache Storage API (commonly used with Service Workers)

### C. In-memory application state

6.  JavaScript memory (variables, React state, Context, Zustand, Redux,
    etc.)

These categories solve different problems. React state is not a
replacement for persistent browser storage, and Cache Storage is not a
general-purpose database.

------------------------------------------------------------------------

## 3. localStorage

`localStorage` is a synchronous key-value storage mechanism provided by
the browser. Data is generally retained across reloads and browser
restarts until it is explicitly removed or browser storage is cleared.

### Characteristics

-   Data is scoped to an origin (scheme + host + port).
-   Data normally persists beyond a tab or browser session.
-   Stores **strings only**.
-   Synchronous API: reads and writes run on the main thread.
-   Commonly has a quota in the several-megabyte range; exact limits
    vary by browser and environment.
-   Not automatically sent with HTTP requests.
-   Same-origin JavaScript can read it, so an XSS vulnerability can
    expose its contents.

### Common methods

``` js
// Create or update
localStorage.setItem("theme", "dark");

// Read (returns a string or null)
const theme = localStorage.getItem("theme");

// Delete one key
localStorage.removeItem("theme");

// Delete all keys for this origin
localStorage.clear();
```

### Store objects and arrays

Convert structured data to JSON before storing it.

``` js
const preferences = {
  theme: "dark",
  language: "en",
};

localStorage.setItem("preferences", JSON.stringify(preferences));

const savedPreferences = JSON.parse(
  localStorage.getItem("preferences") || "{}"
);
```

`JSON.parse()` can throw if the stored value is invalid. Production code
should handle malformed or outdated data.

``` js
function readJSON(key, fallback) {
  try {
    const value = localStorage.getItem(key);
    return value === null ? fallback : JSON.parse(value);
  } catch {
    return fallback;
  }
}
```

### Suitable use cases

-   Theme and display preferences.
-   Non-sensitive settings.
-   Small, non-sensitive client-side preferences that should survive
    restarts.

### Avoid using it for

-   Passwords.
-   Session IDs or long-lived bearer tokens.
-   Sensitive personal or financial data.
-   Large datasets or frequent high-volume writes.

------------------------------------------------------------------------

## 4. sessionStorage

`sessionStorage` is a synchronous key-value store designed for a page
session. It is separated by origin and top-level browsing context
(typically a tab).

### Characteristics

-   Data survives reloads and restores within the same page session.
-   Closing the tab/window normally ends that page session and clears
    its storage.
-   A newly opened independent tab normally has a separate session.
-   A tab opened with an opener can initially receive a copy of the
    opener's session storage; afterward, the stores are separate.
-   Stores strings only.
-   Synchronous API.
-   Not automatically sent with HTTP requests.

### Methods

``` js
sessionStorage.setItem("step", "2");

const step = sessionStorage.getItem("step");

sessionStorage.removeItem("step");

sessionStorage.clear();
```

### Suitable use cases

-   Multi-step form progress for one tab.
-   Temporary filters or navigation state.
-   Short-lived UI workflow data.
-   A temporary draft that should not remain after the tab session ends.

Do not assume session storage is secure. JavaScript running on the same
origin can access it.

------------------------------------------------------------------------

## 5. Cookies

Cookies are small name-value pieces of data stored by the browser and
associated with a domain/path. Depending on their attributes, browsers
may automatically attach them to matching HTTP requests.

### Characteristics

-   A cookie can be session-only or have an expiration (`Expires` or
    `Max-Age`).
-   Commonly limited to roughly 4 KB per cookie.
-   Can be scoped using `Domain` and `Path`.
-   Can be sent automatically with matching requests.
-   `Secure` restricts transmission to HTTPS.
-   `HttpOnly` prevents JavaScript access through `document.cookie`.
-   `SameSite` controls cross-site sending behavior and helps mitigate
    CSRF.
-   Cookies are not a general-purpose store for large application data.

### Example: JavaScript-readable cookie

``` js
document.cookie = "language=en; Path=/; Max-Age=86400; SameSite=Lax; Secure";
```

This example is appropriate only when JavaScript access is intended and
the site uses HTTPS. `document.cookie` cannot create an `HttpOnly`
cookie.

### Important cookie attributes

  -----------------------------------------------------------------------
  Attribute                           Meaning
  ----------------------------------- -----------------------------------
  `Expires`                           Absolute expiry date/time

  `Max-Age`                           Lifetime in seconds

  `Domain`                            Hosts to which the cookie applies

  `Path`                              URL path scope

  `Secure`                            Send only over secure connections

  `HttpOnly`                          Hide cookie from JavaScript

  `SameSite`                          Restrict cross-site cookie sending
                                      (`Strict`, `Lax`, `None`)
  -----------------------------------------------------------------------

### Authentication recommendation

For many web applications, a server-managed session identifier in a
cookie configured with `HttpOnly`, `Secure`, and an appropriate
`SameSite` policy is safer than storing bearer tokens in `localStorage`.

Cookie-based authentication still needs a deliberate CSRF strategy.
`SameSite` is useful protection, but the correct design depends on the
application's domain and request flows.

### Suitable use cases

-   Server-managed login sessions.
-   Session identifiers.
-   Small server-required preferences.

Never put passwords or sensitive data directly into cookies. A cookie is
not automatically safe just because it is a cookie.

------------------------------------------------------------------------

## 6. IndexedDB

IndexedDB is an asynchronous, transactional, client-side database for
storing larger amounts of structured data.

### Characteristics

-   Stores JavaScript values, including objects and structured data.
-   Organizes data into object stores.
-   Supports indexes and transactions.
-   Asynchronous API, so database operations do not block the main
    thread in the same way as Web Storage.
-   Storage quotas are browser-managed and vary.
-   Data is generally persistent until deleted, evicted, or cleared.
-   IndexedDB data is scoped to an origin.
-   It is not automatically sent with HTTP requests.

### Suitable use cases

-   Offline-first applications.
-   Large structured datasets.
-   Cached records and user-generated drafts.
-   Data that needs indexed lookup and transactions.

### Example using a wrapper

The native IndexedDB API is relatively verbose. Libraries such as `idb`
and Dexie make it easier to work with.

Conceptual example using the `idb` package:

``` js
import { openDB } from "idb";

const dbPromise = openDB("app-db", 1, {
  upgrade(db) {
    db.createObjectStore("notes", { keyPath: "id" });
  },
});

export async function saveNote(note) {
  const db = await dbPromise;
  await db.put("notes", note);
}

export async function getNote(id) {
  const db = await dbPromise;
  return db.get("notes", id);
}
```

Install the wrapper before using it:

``` bash
npm install idb
```

------------------------------------------------------------------------

## 7. Cache Storage API

Cache Storage stores `Request`/`Response` pairs. It is commonly used by
Service Workers to support offline experiences and control caching of
network resources.

### Characteristics

-   Stores HTTP request and response objects.
-   Asynchronous API.
-   Useful for caching assets and selected GET responses.
-   Often used with Service Workers and Progressive Web Apps (PWAs).
-   Cache entries need an explicit update and invalidation strategy.
-   It is not a replacement for IndexedDB when storing arbitrary
    application records.

### Basic example

``` js
async function cacheAsset() {
  const cache = await caches.open("app-v1");
  await cache.add("/styles.css");
}

async function readCachedAsset() {
  const cache = await caches.open("app-v1");
  return cache.match("/styles.css");
}
```

In a real application, caching strategies should account for versioning,
stale data, failures, and cache cleanup.

------------------------------------------------------------------------

## 8. In-memory state

In-memory data exists while the JavaScript application/runtime is alive.
Examples include:

-   Local variables.
-   React `useState` and `useReducer`.
-   React Context.
-   Zustand or Redux stores.

### Characteristics

-   Very fast to access.
-   Usually cleared on a full page reload or when the page/runtime is
    discarded.
-   Not automatically persisted.
-   Suitable for transient UI and application state.

### React example

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((current) => current + 1)}>
      Count: {count}
    </button>
  );
}
```

Use in-memory state for things such as an open modal, current tab,
unsaved temporary UI state, or data already managed by a server-state
library.

------------------------------------------------------------------------

## 9. Comparison table

  --------------------------------------------------------------------------------------------------------------------------
  Feature         localStorage   sessionStorage   Cookies                 IndexedDB         Cache Storage      In-memory
  --------------- -------------- ---------------- ----------------------- ----------------- ------------------ -------------
  Typical         Until cleared  Page session     Configurable            Until             Until              Runtime
  lifetime                                                                cleared/evicted   cleared/evicted    

  Data model      Strings        Strings          Small strings           Structured values Request/Response   JS values

  API             Synchronous    Synchronous      `document.cookie` /     Asynchronous      Asynchronous       Synchronous
                                                  HTTP                                                         access

  Approx.         Several MB     Several MB       \~4 KB per cookie       Browser-managed   Browser-managed    Memory
  capacity                                                                                                     available

  Sent with HTTP  No             No               Yes, when applicable    No                No                 No
  automatically                                                                                                

  Main use        Preferences    Tab workflow     Server                  Client database   Network asset      UI/app state
                                                  communication/session                     caching            
  --------------------------------------------------------------------------------------------------------------------------

**Note:** Capacity and eviction behavior are browser-dependent. Treat
any quoted size as an approximation, not a guaranteed limit.

------------------------------------------------------------------------

## 10. How to choose the right storage

  -----------------------------------------------------------------------
  Requirement                         Good starting choice
  ----------------------------------- -----------------------------------
  Theme preference                    `localStorage`

  Language preference                 `localStorage` or server profile

  Temporary multi-step form           `sessionStorage` or in-memory state

  Server-managed authentication       Secure, HttpOnly cookie
  session                             

  Large offline records               IndexedDB

  Offline static assets               Cache Storage + Service Worker

  Open modal state                    React state

  Shared transient UI state           Context / Zustand / Redux

  Server data fetching and caching    TanStack Query; optionally persist
                                      selectively
  -----------------------------------------------------------------------

### Practical React architecture

A clean application should separate storage access from components.

Example structure:

``` text
src/
├── app/
│   ├── providers/
│   └── routes/
├── features/
│   └── preferences/
│       ├── components/
│       ├── hooks/
│       └── services/
├── shared/
│   ├── storage/
│   │   ├── localStorage.ts
│   │   ├── sessionStorage.ts
│   │   └── indexedDB.ts
│   └── utils/
└── main.tsx
```

Example storage utility:

``` js
export const localStore = {
  get(key) {
    return localStorage.getItem(key);
  },

  set(key, value) {
    localStorage.setItem(key, value);
  },

  remove(key) {
    localStorage.removeItem(key);
  },
};
```

For a TypeScript project, add typed JSON helpers and explicit error
handling. Components should depend on a small storage abstraction rather
than repeating raw browser API calls everywhere.

------------------------------------------------------------------------

## 11. Security and production considerations

1.  **XSS:** Any JavaScript-accessible storage (including local and
    session storage, and non-HttpOnly cookies) can be read by injected
    same-origin scripts. Prevent XSS with safe rendering, careful
    handling of untrusted HTML, dependency hygiene, and a suitable
    Content Security Policy.
2.  **Do not store secrets in browser storage:** Avoid passwords,
    private keys, and sensitive tokens in local/session storage.
3.  **HttpOnly cookies:** JavaScript cannot read them, which reduces
    token theft through XSS, but XSS can still perform actions as the
    user.
4.  **CSRF:** Cookies may be attached automatically. Use an appropriate
    SameSite policy and, where needed, CSRF tokens or other server-side
    protections.
5.  **Validate stored data:** Client storage can be modified by users,
    extensions, or scripts. Never trust it for authorization, prices,
    roles, or other security decisions.
6.  **Handle quota errors:** Writes can fail. Handle exceptions and
    avoid assuming storage is unlimited.
7.  **Version stored data:** App updates can change data structures.
    Include a version or migration strategy for persistent data.
8.  **Clear data on logout when appropriate:** Remove user-specific
    cached or persisted data, while ensuring the server invalidates the
    session.
9.  **Avoid excessive synchronous storage work:** Large or frequent Web
    Storage operations can block the main thread.
10. **Private browsing and eviction:** Persistence and quota behavior
    can differ in private modes and under storage pressure.

------------------------------------------------------------------------

# 12. Interview Questions and Answers

## Beginner level

### Q1. What is browser storage?

**Answer:** Browser storage refers to client-side mechanisms that let a
web application retain data. Examples include localStorage,
sessionStorage, cookies, IndexedDB, and Cache Storage.

### Q2. What is the difference between localStorage and sessionStorage?

**Answer:** Both are synchronous key-value stores that hold strings and
are scoped by origin. localStorage normally persists across browser
restarts, while sessionStorage is associated with a page session and
normally ends when that tab/window session ends.

### Q3. Does localStorage store objects directly?

**Answer:** No. Web Storage stores strings. Use `JSON.stringify()` to
serialize an object and `JSON.parse()` to convert it back.

### Q4. Does localStorage data get sent to the backend automatically?

**Answer:** No. The application must read it and explicitly include it
in a request. Cookies, in contrast, can be attached automatically to
matching HTTP requests.

### Q5. What happens to sessionStorage after refreshing a page?

**Answer:** It normally remains available after a reload in the same
page session. Closing the tab/window generally ends that session.

### Q6. What is the difference between cookies and localStorage?

**Answer:** Cookies are small and can be sent automatically with
matching HTTP requests. localStorage is larger in typical usage, is only
accessed by client-side code, and is not automatically sent to the
server.

### Q7. What is the storage capacity of localStorage?

**Answer:** It is browser-dependent and commonly around 5--10 MB per
origin. It is safer to describe this as an approximate range rather than
a fixed guarantee.

### Q8. Are localStorage and sessionStorage synchronous or asynchronous?

**Answer:** Both are synchronous. IndexedDB and Cache Storage are
asynchronous.

## Intermediate level

### Q9. What is IndexedDB?

**Answer:** IndexedDB is an asynchronous, transactional browser database
that stores structured data. It is useful for large datasets and
offline-first applications.

### Q10. What is Cache Storage?

**Answer:** Cache Storage stores request and response pairs. It is
commonly used with Service Workers to cache application assets and
support offline experiences.

### Q11. Can two tabs share sessionStorage?

**Answer:** Independent tabs generally have separate sessionStorage
areas. A tab opened with an opener may initially receive a copy, but
subsequent changes are independent.

### Q12. Can JavaScript access an HttpOnly cookie?

**Answer:** No. The browser prevents access to an HttpOnly cookie
through JavaScript APIs such as `document.cookie`. The browser can still
send it with eligible requests.

### Q13. What is the purpose of the Secure cookie attribute?

**Answer:** It restricts the cookie to secure transport, normally HTTPS.

### Q14. What is SameSite?

**Answer:** SameSite controls whether a cookie is included in cross-site
requests. Common values are Strict, Lax, and None. `SameSite=None`
requires `Secure` in modern browsers.

### Q15. Why should we not store authentication tokens in localStorage?

**Answer:** JavaScript can read localStorage. If an attacker exploits
XSS, injected code may steal a stored token. A server-managed session
using a Secure, HttpOnly cookie can reduce that token-exfiltration risk.
Cookie-based designs still need CSRF protection.

### Q16. What is XSS?

**Answer:** Cross-Site Scripting is a vulnerability where an attacker
causes malicious script to execute in a user's browser in the context of
a trusted site. It can expose JavaScript-readable data and perform
actions as the user.

### Q17. What is CSRF?

**Answer:** Cross-Site Request Forgery tricks a browser into making an
unwanted request to a site where the user is authenticated. Cookie-based
authentication needs suitable CSRF defenses.

### Q18. What happens if localStorage contains invalid JSON?

**Answer:** `JSON.parse()` throws a `SyntaxError`. Use `try/catch`,
validate the parsed structure, and fall back to a safe default or
migrate the data.

## Advanced / system-design level

### Q19. How would you store large offline data in a React application?

**Answer:** I would use IndexedDB, potentially through a wrapper such as
Dexie or `idb`. I would design object stores and indexes around access
patterns, use transactions, and plan for schema migrations and quota
failures.

### Q20. How would you support offline access to a React application?

**Answer:** I would use a Service Worker and Cache Storage for the app
shell and suitable network resources. I would use IndexedDB for
structured offline records, define cache versioning and invalidation,
and reconcile offline changes with the server when connectivity returns.

### Q21. Where would you store a user's theme preference?

**Answer:** localStorage is a reasonable choice when the preference only
needs to persist in that browser. If the preference must follow the user
across devices, I would store it in the backend profile and optionally
cache it locally.

### Q22. How would you handle storage changes across browser tabs?

**Answer:** The `storage` event can notify other documents when
localStorage changes. It does not fire in the same window that made the
change. For more advanced cross-tab communication, I might use
`BroadcastChannel`.

### Q23. What is the difference between client state and server state?

**Answer:** Client state is owned by the UI, such as an open dialog or
selected tab. Server state is data fetched from and ultimately owned by
a backend, such as user details or orders. Libraries such as TanStack
Query help manage server-state fetching, caching, and synchronization.

### Q24. Is browser storage secure?

**Answer:** Browser storage is not a trusted security boundary. Users
and same-origin scripts can often read or modify it. The server must
validate permissions and business-critical values. Sensitive session
credentials should use a carefully designed authentication approach.

### Q25. How would you handle a storage quota error?

**Answer:** I would catch write failures, avoid storing unnecessary
data, remove obsolete caches where safe, and provide a fallback. For
larger datasets, I would use IndexedDB and monitor storage usage where
supported.

### Q26. How would you migrate stored data after a frontend release?

**Answer:** I would store a schema version with persisted data, validate
it during startup, and run explicit migrations. If migration fails, I
would recover safely by clearing or replacing only the affected
application data.

### Q27. Should API responses be stored in localStorage?

**Answer:** Not by default. For server-state caching I would generally
use a library such as TanStack Query. If persistence or offline access
is required, I would selectively persist data with clear expiration,
invalidation, and security rules. Cache Storage or IndexedDB may be more
appropriate depending on the data.

### Q28. What is the difference between IndexedDB and localStorage?

**Answer:** localStorage is a simple synchronous string store. IndexedDB
is asynchronous and supports structured values, indexes, and
transactions, making it better suited to larger and more complex
datasets.

------------------------------------------------------------------------

## 13. Quick revision

  Question                                Short answer
  --------------------------------------- ---------------------------------
  Persistent browser key-value storage?   localStorage
  Tab/page-session key-value storage?     sessionStorage
  Small data sent with HTTP requests?     Cookies
  JavaScript-inaccessible cookie?         HttpOnly cookie
  Structured offline database?            IndexedDB
  Request/response caching?               Cache Storage
  Temporary React UI state?               useState / useReducer
  Shared in-memory state?                 Context / Zustand / Redux
  Async browser database?                 IndexedDB
  Sync Web Storage APIs?                  localStorage and sessionStorage

## 14. Final interview takeaway

Do not memorize only definitions. Be ready to explain **why** you
selected a storage mechanism:

-   Choose localStorage for small, non-sensitive preferences that should
    persist.
-   Choose sessionStorage for temporary, tab-scoped workflows.
-   Choose HttpOnly cookies for many server-managed authentication
    sessions, with CSRF protection.
-   Choose IndexedDB for larger structured offline data.
-   Choose Cache Storage for network resources and offline assets.
-   Choose React state or a state-management library for transient
    application state.

A strong frontend engineer considers persistence, performance, security,
data ownership, synchronization, and failure handling before selecting
storage.
