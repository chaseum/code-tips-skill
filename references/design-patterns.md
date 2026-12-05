# Design Patterns

Use these examples when the stated problem appears in the code. Each pair is an independent JavaScript example.

## DP-01 · Share state at the application boundary

When multiple screens represent one application preference, give them the same settings object. The Singleton in the source enforces access to one instance. Creating it at the application boundary and passing it explicitly also keeps tests and independent app instances isolated. Keep separate instances for independent workspaces or users.

**Before**

```javascript
const editorSettings = { theme: "light" };
const previewSettings = { theme: "light" };
editorSettings.theme = "dark";
console.log(previewSettings.theme); // light
```

**After**

```javascript
const settings = { theme: "light" };
const editorSettings = settings;
const previewSettings = settings;
editorSettings.theme = "dark";
console.log(previewSettings.theme); // dark
```

[S4 Codes, Singleton, settings example](https://www.youtube.com/watch?v=aIxgMyHAF08&t=45s)

## DP-02 · Clone a configured object

Use Prototype when callers repeatedly recreate the same configured object with minor variations. Copy nested mutable state that should be independent. A constructor with a few defaults is enough when the initial configuration is simple.

**Before**

```javascript
const email = { retries: 3, labels: ["support"], destination: "email" };
const chat = { retries: 3, labels: ["support"], destination: "chat" };
chat.labels.push("urgent");
```

**After**

```javascript
const template = { retries: 3, labels: ["support"] };

function createDelivery(destination) {
  return { ...structuredClone(template), destination };
}

const email = createDelivery("email");
const chat = createDelivery("chat");
chat.labels.push("urgent");
```

[S4 Codes, Prototype, cloning configured game objects](https://www.youtube.com/watch?v=5DdYATFy9mY&t=55s)

## DP-03 · Build in steps when configuration accumulates

Use Builder when options accumulate across steps and the final object has invariants spanning those options. Keep the validation at the construction boundary. For one call site with all options in hand, a validating function with named options is usually enough.

**Before**

```javascript
const request = { method: "GET", body: "status=ready" };
```

**After**

```javascript
function requestBuilder() {
  let method = "GET";
  let body;
  return {
    setMethod(value) { method = value; },
    setBody(value) { body = value; },
    build() {
      if (method === "GET" && body !== undefined) {
        throw new Error("GET requests cannot have a body");
      }
      return { method, body };
    },
  };
}

const builder = requestBuilder();
builder.setBody("status=ready");
builder.setMethod("POST");
const request = builder.build();
```

[S4 Codes, Builder, request configuration](https://www.youtube.com/watch?v=CypKfWiypc4&t=35s)

## DP-04 · Select a family of related products once

Use Abstract Factory when a caller needs several compatible products and each environment supplies a set. Select the family at the application boundary and pass it to consumers. Use one ordinary factory when only one product varies.

**Before**

```javascript
function settingsView(platform) {
  const button = platform === "desktop" ? "desktop-button" : "web-button";
  const menu = platform === "web" ? "desktop-menu" : "web-menu";
  return { button, menu };
}
```

**After**

```javascript
const desktopWidgets = {
  button: () => "desktop-button",
  menu: () => "desktop-menu",
};
const webWidgets = {
  button: () => "web-button",
  menu: () => "web-menu",
};

function settingsView(widgets) {
  return { button: widgets.button(), menu: widgets.menu() };
}

const platform = "web";
const widgets = platform === "desktop" ? desktopWidgets : webWidgets;
const view = settingsView(widgets);
```

[S4 Codes, Abstract Factory, platform widgets](https://www.youtube.com/watch?v=SA6s99V2LiU&t=40s)

## DP-05 · Move implementation selection out of the consumer

Use a factory function when several implementations share one contract and the consumer would otherwise repeat or own construction choices. Keep validation of unsupported selections explicit. A direct constructor is enough for a single implementation with simple setup.

**Before**

```javascript
function formatReport(format, rows) {
  if (format === "json") return JSON.stringify(rows);
  if (format === "text") return rows.join("\n");
  throw new Error("Unsupported format");
}
```

**After**

```javascript
function createFormatter(format) {
  if (format === "json") return { render: rows => JSON.stringify(rows) };
  if (format === "text") return { render: rows => rows.join("\n") };
  throw new Error("Unsupported format");
}

function formatReport(formatter, rows) {
  return formatter.render(rows);
}

formatReport(createFormatter("text"), ["ready"]);
```

[S4 Codes, Factory, separating payment selection from checkout](https://www.youtube.com/watch?v=GfGGPPxdKjo&t=45s)

## DP-06 · Adapt an incompatible interface at the boundary

Use Adapter when an existing dependency cannot meet the contract your callers use directly. Keep conversions and error translation in the adapter. If the dependency cannot provide the required guarantees, change the contract or choose another dependency.

**Before**

```javascript
const legacyTimer = { elapsedSeconds: () => 90 };
const elapsedLabel = () => `${legacyTimer.elapsedSeconds() * 1000} ms`;
const expired = limitMs => legacyTimer.elapsedSeconds() * 1000 >= limitMs;
```

**After**

```javascript
const legacyTimer = { elapsedSeconds: () => 90 };
const timer = {
  elapsedMs: () => legacyTimer.elapsedSeconds() * 1000,
};
const elapsedLabel = () => `${timer.elapsedMs()} ms`;
const expired = limitMs => timer.elapsedMs() >= limitMs;
```

[S4 Codes, Adapter, converting an incompatible sensor reading](https://www.youtube.com/watch?v=NnkaDratIaw&t=27s)

## DP-07 · Compose two things that vary independently

Use Bridge when each combination of a policy and implementation is becoming its own variant. Give the policy a stable implementation contract so adding a variant on either side leaves the other side alone. A direct implementation is often simpler if only one side varies.

**Before**

```javascript
const emailReport = title => `email: Report: ${title}`;
const chatReport = title => `chat: Report: ${title}`;
const emailAlert = title => `email: Alert: ${title}`;
const chatAlert = title => `chat: Alert: ${title}`;
```

**After**

```javascript
const sendEmail = message => `email: ${message}`;
const sendChat = message => `chat: ${message}`;

const report = (send, title) => send(`Report: ${title}`);
const alert = (send, title) => send(`Alert: ${title}`);
```

[S4 Codes, Bridge, independent notification types and channels](https://www.youtube.com/watch?v=wiL65LA9xc0&t=35s)

## DP-08 · Give leaves and groups a shared operation

Use Composite when a tree contains both individual items and nested groups, and both can answer the same question. Let each group delegate to its children. Keep group-only operations separate and validate that the input is acyclic if it comes from elsewhere.

**Before**

```javascript
function totalBytes(entry) {
  if (entry.kind === "file") return entry.bytes;
  if (entry.kind === "folder") {
    return entry.children.reduce((sum, child) => sum + totalBytes(child), 0);
  }
  throw new Error("Unknown entry");
}

const file = bytes => ({ kind: "file", bytes });
const folder = (...children) => ({ kind: "folder", children });
const size = totalBytes(folder(file(12), folder(file(8))));
```

**After**

```javascript
const file = bytes => ({ totalBytes: () => bytes });
const folder = (...children) => ({
  totalBytes: () => children.reduce((sum, child) => sum + child.totalBytes(), 0),
});

const size = folder(file(12), folder(file(8))).totalBytes();
```

[S4 Codes, Composite, calculating the duration of nested playlists](https://www.youtube.com/watch?v=g6Q_OwN9n84&t=38s)
