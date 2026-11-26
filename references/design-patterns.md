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
