# ember-tribe

An addon that connects EmberJS to Tribe API, bridging the gap between backend data structures and frontend application development. It helps you make an Ember app based on Junction's Blueprint file, also called `types.json`.

Tribe is a project management framework built for ease of collaboration - https://github.com/tribe-framework/tribe

---

## Table of Contents

- [Installation and Setup](#installation-and-setup)
- [Folder Structure](#folder-structure)
- [Best Practices for AI Generated Code](#best-practices-for-ai-generated-code)
  - [Code Rules](#code-rules)
  - [Storylang Rules](#storylang-rules)
    - [Types](#types)
    - [Routes](#routes)
    - [Controllers](#controllers)
    - [Helpers](#helpers)
    - [Modifiers](#modifiers)
    - [Services](#services)
    - [Components](#components)
- [Storylang](#storylang)
  - [Storylang CLI](#storylang-cli)
  - [Storylang Viewer](#storylang-viewer)
  - [Storylang.json Documentation](#storylangjson-documentation)
    - [Types](#1-types)
    - [Routes](#2-routes)
    - [Helpers](#3-helpers)
    - [Modifiers](#4-modifiers)
    - [Services](#5-services)
    - [Components](#6-components)
    - [Data Types Reference](#data-types-reference)
    - [Integration with Other Files](#integration-with-other-files)
- [EmberJS](#emberjs)
  - [Ember-Tribe Development Guide](#ember-tribe-development-guide)
    - [EmberData Integration](#emberdata-integration)
    - [Route Generation](#route-generation)
    - [Helper System](#helper-system)
    - [Modifier System](#modifier-system)
    - [Services Integration](#services-integration)
    - [Component Architecture](#component-architecture)
    - [Forms and Input Fields](#forms-and-input-fields)
    - [Rendering Editor.js Content](#rendering-editorjs-content)
    - [Real-time Messaging (Centrifugo)](#real-time-messaging-centrifugo)
  - [Deploying to Junction (Self-Hosted)](#deploying-to-junction-self-hosted)

---

## Installation and Setup

### Prerequisites

- Ember CLI v7.x (Vite + Embroider app blueprint)
- Node.js (latest LTS)
- Junction (optional) - via https://junction.express (cloud version) or https://tribe-framework.org (open source version)

### Installation

```bash
ember install ember-tribe
```

- Enter `TRIBE_API_URL` and `TRIBE_API_KEY` in `.env` file (copy of `.env.sample`). You can find these values in the Junction dashboard at [junction.express](https://junction.express) (cloud) or your self-hosted Tribe admin panel.

---

The addon automatically configures following essential packages:

**Ember Addons:** `ember-modifier`, `@nullvoxpopuli/ember-composable-helpers`, `ember-truth-helpers`, `ember-svg-jar`, `ember-math-helpers`, `ember-cli-string-helpers`, `ember-file-upload`, `ember-basic-dropdown`, `ember-power-select`, `ember-click-outside`, `tracked-built-ins`, `ember-keyboard`, `ember-concurrency`, `ember-animated`

**NPM Packages:** `dotenv`, `sass`, `bootstrap`, `@popperjs/core`, `animate.css`, `video.js`, `swiper`, `howler`, `ripplet.js`, `@ember/string`, `@editorjs/editorjs` (with `image`, `header`, `raw`, `code`, `marker`, `delimiter`, `quote`, `list`, `attaches`, `footnotes`, `table` tools), `editorjs-hyperlink`, `miragejs`, `papaparse`, `sortablejs`, `highlight.js`, `uuid`, `pretty-print-json`, `markdown-it` (with `footnote`, `task-lists`, `emoji`, `anchor`, `texmath` plugins), `katex`, `mermaid`, `dompurify`

**Built-in features that can be used in routes and components**:

- **Layout**: `table`, `figure`, `accordion`, `card`, `list-group`, `navbar`, `nav`, `tab`, `breadcrumb`
- **Interactive**: `button`, `button-group`, `dropdown`, `modal`, `collapse`, `offcanvas`, `pagination`, `popover`, `tooltip`, `swiper-carousel`, `videojs-player`, `howlerjs-player`, `input-field`, `input-group`, `textarea`, `checkbox`, `radio`, `range`, `select`, `multi-select`, `date`, `file-uploader`, `alert`, `badge`, `toast`, `placeholder`, `progress`, `spinner`, `scrollspy`

**Preinstalled services in ember-tribe**:

- `store`: WarpDrive legacy store (`useLegacyStore` from `@warp-drive/legacy`) for CRUD operations
- `router`: Ember router service for navigation
- `types`: Automatic model generation from backend tracks
- `cookies`: `setCookie`, `getCookie` and `eraseCookie` actions

**Preinstalled components**: `editorjs` (renders Editor.js JSON), `storylang` (visualises `public/storylang.json`), `csv-file` (renders a `csv-file` field as a searchable Bootstrap table), `html-file` (renders an `html-file` field in a scrollable, script-enabled iframe), `md-file` (renders an `md-file` field as Markdown with GFM, footnotes, KaTeX, Mermaid, emoji and heading anchors)

**Preinstalled helpers**: `file-url` (resolves an uploaded file object or path against `TRIBE_API_URL`)

**Preinstalled modifiers**: `did-insert`, `set-style`

---

## Folder Structure

```
app/
├── adapters/application.js
├── serializers/application.js
├── models/webapp.js
├── routes/
├── templates/
├── controllers/
├── components/
├── helpers/
├── modifiers/
├── services/
├── styles/app.scss
├── app.js
└── router.js
public/
├── storylang.json
├── _init.php
├── _head.php
├── _head_footer.php
├── _body.php
├── _body_footer.php
└── composer.json
index.html
vite.config.mjs
storylang
php-dist
installer.sh
```

Route templates and components are single-file `.gjs` modules.

---

## Best Practices for AI generated code

These rules are **mandatory** for all Tribe-compatible code. Follow them strictly and do not deviate unless explicitly instructed.

### Code Rules

1. **EmberJS 7.x Compatibility — Strictly Required**
   All generated code must be strictly compatible with EmberJS 7.x, built with Vite and Embroider.

2. **Template Tag Format (`.gjs`) — Required**
   Write every component and route template as a `.gjs` file using `<template>` tags. Do not create `.hbs` files. Import every component, helper and modifier used in a template explicitly at the top of the file.

3. **Bootstrap 5.x — Required Foundation**
   Use Bootstrap 5.x as the sole design system for all layout, spacing, and responsive behaviour. Do not introduce custom CSS frameworks or utility libraries that conflict with Bootstrap. Follow Bootstrap conventions strictly.

4. **Backend Field Access**
   Always access backend fields through the `modules` object — e.g. `object.modules.field_name`. Never access backend fields directly.

5. **npm Packages over Ember Addons**
   When an npm package and an Ember addon offer equivalent functionality, always prefer the npm package for better long-term compatibility.

6. **Icons — FontAwesome 7.x Only**
   Use FontAwesome 7.x for all icons. It is loaded from CDN in `index.html`. Do not use any other icon library unless the project description explicitly specifies one.

7. **Animations — Subtle and Purposeful**
   If animations are needed, use `animate.css`. Keep animations subtle — prefer fades and minimal slides. Avoid anything that feels flashy or distracting.

8. **EmberData Caching**
   When data has already been loaded into the store, retrieve it with `peekRecord` instead of making a new network request.

9. **Backend Filtering over Frontend Filtering**
   For sorting and filtering data, always use `this.store.query` with backend query parameters. Do not filter or sort arrays on the frontend when the backend can do it.

---

### Storylang Rules

Follow this strict order of thinking when designing any feature:

> **Understand Types → Routes → Controllers → Helpers → Modifiers → Services → Components**

Always begin by understanding your data types, then define the routes that load that data, then wire up controllers to handle user actions, then extract reusable template logic into helpers, then isolate DOM behaviour into modifiers, then move app-wide logic into services, and finally — only when the project's scale warrants it — extract repeatable UI into components.

---

**Types**

10. **Start by Understanding Your Data**
    Before writing any code, read the project description and `types.json` to understand the data model. Every architectural decision that follows — which routes to create, which services to build, whether components are even needed — depends on a clear understanding of the underlying types.

---

**Routes**

11. **Route Naming**
    Match route names to user mental models. Use consistent, predictable naming conventions so that routes are self-documenting.

12. **Routes Are for Fetching, Not Logic**
    Routes should primarily perform read/fetch operations and pass data down to components or services. Keep JavaScript in routes to a minimum — business logic belongs in components and services, not routes.

13. **Route Parameters**
    Keep `get_vars` minimal and meaningful. Load only the data types that each specific route actually needs — avoid over-fetching.

---

**Controllers**

14. **Controllers Bridge Routes and Templates**
    Controllers sit between routes and templates, handling query parameters, user actions, and transient UI state that belongs to a specific route. Keep controllers focused — they are not a place for business logic or data fetching.

15. **Keep Controllers Thin**
    Delegate complex logic to services. A controller should primarily expose tracked properties and actions that the corresponding template needs directly.

---

**Helpers**

16. **Helpers Must Be Pure and Stateless**
    A helper receives input and returns output — nothing else. Helpers must have no side effects and must not interact with the store, services, or DOM.

---

**Modifiers**

17. **Modifiers Own All DOM Interaction**
    Any direct DOM manipulation or third-party library initialisation must live in a modifier.

---

**Services**

18. **Services Are the Core Logic Layer**
    Services hold the primary business logic of the application. They interact with both routes and components and are the single source of truth for app-wide behaviour.

19. **Keep Services Stateless When Possible**
    Avoid storing transient state in services. Where services must depend on one another, use dependency injection.

20. **All Backend Calls Must Live Inside `@action` Functions**
    Any call to a `/custom/*.php` script must be made from within an `@action` function. This rule makes backend interactions explicit, traceable, and user-initiated by design.

21. **Plain Methods Belong in `functions`, Not `actions`**
    Internal methods, which carry no special Ember semantics, should be traced automatically under the `functions` key in `storylang.json`. Do not decorate them with `@action`. Keeping `actions` reserved for user-facing interactions makes the intent of each method immediately clear to anyone reading the spec.

22. **Getters Are Derived Properties — Not Actions or Functions**
    Native JavaScript `get` accessors (e.g. `get trustScoreColor()`) derive a display value, CSS class, or conditional flag from `this.args` or other state. They carry no side effects and require no `@action` decorator. Storylang captures them under the `getters` key, separate from `actions` and `functions`, so the distinction between user-facing interactions, internal logic, and pure derived state is always explicit in the spec.

---

**Components**

23. **Components are not always required**
    Before creating components, assess the scale of the project from its description. On small projects, fewer files means higher code readability — collapsing template logic directly into route templates is often the right call. On larger projects, the opposite is true: extracting repeatable UI into named components improves clarity, maintainability, and testability. Make this decision deliberately at the start, not as an afterthought.

---

## Storylang

### Storylang CLI

ember-tribe ships with a command-line tool called `storylang` that synchronises the `public/storylang.json` specification with the actual Ember project files.

#### Usage

```bash
node storylang
```

Scans the current Ember project and writes/updates `public/storylang.json` from the actual files that exist in the `app/` directory. It reads `.gjs`, `.gts`, `.js` and `.ts` files, splits `<template>` blocks from their JavaScript, and resolves imported helpers, modifiers and components back to their slugs.

**Example:**

```bash
cd /path/to/ember/app

node storylang
# => public/storylang.json updated from project files
```

#### Merge Behaviour

- Entries are matched by `slug`. Older entries keyed by `name` are migrated to `slug`.
- Fields the scanner does not produce, such as `description` and `used_in`, are kept.
- For `tracked_vars`, `get_vars`, `inherited_args`, `args` and a helper's `return`, a hand-written data type wins over the scanner's guess. The list of names always comes from the scan.
- Entries with no matching file in `app/` are removed.

#### Typical Workflow

Run `node storylang` periodically to keep `public/storylang.json` in sync as the project evolves.

---

### Storylang Viewer

The `index` route renders the preinstalled `storylang` component, which loads `/storylang.json` and draws an arc diagram of routes, services, types, helpers, modifiers and components. Selecting a node opens its details. Replace `app/templates/index.gjs` when the app needs its own home page.

---

### Storylang.json Documentation

#### Overview

Storylang.json is a structured configuration file used in the ember-tribe ecosystem to define the frontend implementation of your application. It is found at `public/storylang.json`. It works in conjunction with your `types.json` (which defines your data types) to create a complete frontend specification.

#### Purpose

The storylang.json file serves as a blueprint for frontend developers to understand:

- What routes, components, services, helpers, modifiers and types are required
- How data flows through the application

#### File Structure

The storylang.json file contains six main sections. Every entry is keyed by `slug`:

```json
{
  "routes": [...],
  "services": [...],
  "types": [...],
  "helpers": [...],
  "modifiers": [...],
  "components": [...]
}
```

#### Section Definitions

#### 1. Types

**Purpose**: Lists every data type from `types.json` that the app reads or writes through the store, and maps each one to the routes, components, services, helpers and modifiers that consume it. `node storylang` collects the slugs from `findRecord`, `query`, `queryRecord`, `peekRecord`, `createRecord` and similar store calls in routes, controllers, components and services. The `used_in` map is written by hand.

**Format**:

```json
{
  "types": [
    {
      "slug": "type-slug", //type slug as defined in `types.json` blueprint
      "used_in": {
        //where this type is used
        "routes": ["route-name"],
        "components": ["component-name"],
        "services": ["service-name"],
        "helpers": ["helper-name"],
        "modifiers": ["modifier-name"]
      }
    }
  ]
}
```

---

#### 2. Routes

**Purpose**: Defines the application's routes and their requirements.

> **Note on controllers**: In `storylang.json`, controllers are not listed as a separate top-level section. Instead, each controller is considered part of its corresponding route — just as a component's backing JavaScript class is part of its component entry. Controller actions, tracked variables, and query parameters should be specified within the route definition they belong to.

**Format**:

```json
{
  "routes": [
    {
      "slug": "route-name", //should match Ember router.js
      "tracked_vars": [{ "<variableName>": "<dataType>" }],
      "get_vars": [{ "<paramName>": "<dataType>" }],
      "getters": ["derived-property-name"],
      "actions": [
        "frontend-action",
        { "backend-action": ["custom/path/file.php"] }
      ],
      "functions": ["helper-method", "compute-something"],
      "helpers": ["helper1"],
      "services": ["service1"],
      "components": ["component1", "component2"]
    }
  ]
}
```

> **Actions format**: `actions` is a mixed array. Pure frontend actions are plain strings. Actions that call one or more `/custom/*.php` scripts are objects whose key is the action name and whose value is the list of PHP paths called — e.g. `{ "save-record": ["custom/records/save.php"] }`.

---

#### 3. Helpers

**Purpose**: Defines custom template helpers — pure functions used in templates to format, compute or transform data for display.

**Format**:

```json
{
  "helpers": [
    {
      "slug": "helper-name",
      "description": "What this helper does",
      "args": [{ "<argumentName>": "<dataType>" }],
      "return": "<dataType>"
    }
  ]
}
```

**Example**:

```json
{
  "helpers": [
    {
      "slug": "format-date",
      "description": "Formats a raw ISO date string into a human-readable date",
      "args": [{ "date": "string" }, { "format": "string" }],
      "return": "string"
    },
    {
      "slug": "truncate-text",
      "description": "Truncates a string to a given character limit and appends an ellipsis",
      "args": [{ "text": "string" }, { "limit": "int" }],
      "return": "string"
    }
  ]
}
```

---

#### 4. Modifiers

**Purpose**: Defines custom Ember modifiers — functions that directly interact with DOM elements to attach behaviour, third-party libraries or event listeners.

**Format**:

```json
{
  "modifiers": [
    {
      "slug": "modifier-name",
      "description": "What DOM behaviour this modifier applies",
      "args": [{ "<argumentName>": "<dataType>" }],
      "services": ["service1"]
    }
  ]
}
```

**Example**:

```json
{
  "modifiers": [
    {
      "slug": "tooltip",
      "description": "Initialises a Bootstrap tooltip on the target element using the provided label",
      "args": [{ "label": "string" }, { "placement": "string" }]
    },
    {
      "slug": "autofocus",
      "description": "Sets focus on the target element when it is inserted into the DOM"
    }
  ]
}
```

---

#### 5. Services

**Purpose**: Defines custom Ember services needed by the application.

**Format**:

```json
{
  "services": [
    {
      "slug": "service-name",
      "tracked_vars": [{ "<variableName>": "<dataType>" }],
      "getters": ["derived-property-name"],
      "actions": [
        "frontend-action",
        { "backend-action": ["custom/path/file.php"] }
      ],
      "functions": ["internal-method"],
      "services": ["dependency1", "dependency2"]
    }
  ]
}
```

**Example**:

```json
{
  "services": [
    {
      "slug": "visualization-builder",
      "tracked_vars": [
        { "dataMatrix": "object" },
        { "availableTypes": "array" }
      ],
      "functions": ["build-visualization"],
      "actions": [
        "reset-state",
        {
          "assemble-data-for-visualization": [
            "custom/visualizations/assemble-data.php"
          ]
        },
        "update-visualization"
      ],
      "services": ["store", "router"]
    }
  ]
}
```

---

#### 6. Components

**Purpose**: Defines reusable UI components that will be built for the application. Nested components use `/` in their slug, e.g. `editorjs/block`.

**Format**:

```json
{
  "components": [
    {
      "slug": "component-name",
      "tracked_vars": [{ "<variableName>": "<dataType>" }],
      "inherited_args": [{ "<argumentName>": "<argType>" }],
      "getters": ["derived-property-name"],
      "actions": [
        "frontend-action",
        { "backend-action": ["custom/path/file.php"] }
      ],
      "functions": ["internal-method"],
      "helpers": ["helper1", "helper2"],
      "modifiers": ["modifier1"],
      "services": ["service1", "service2"]
    }
  ]
}
```

**Example**:

```json
{
  "components": [
    {
      "slug": "file-summary-card",
      "tracked_vars": [{ "isSelected": "bool" }, { "isExpanded": "bool" }],
      "inherited_args": [
        { "file": "var" },
        { "on-edit": "action" },
        { "on-delete": "action" }
      ],
      "getters": ["trust-score-color", "display-label"],
      "actions": [
        "toggle-selection",
        "expand-details",
        { "save-file": ["custom/files/save.php"] },
        { "delete-file": ["custom/files/delete.php"] }
      ],
      "helpers": ["format-date", "truncate-text"],
      "modifiers": ["tooltip"],
      "services": ["store", "router"]
    }
  ]
}
```

---

#### Data Types Reference

#### Data Types (dataType)

- `string`: Text values
- `int`: Integer numbers
- `bool`: Boolean true/false
- `array`: List of items
- `object`: Complex data structure

#### Argument Types (argType)

- `var`: Passed data/state
- `function`: Callback function
- `get`: Get function
- `action`: User interaction handler

---

#### Integration with Other Files

#### With types.json

- Type slugs used in store calls should match type slugs from `types.json`
- The `types` section in storylang.json is the explicit bridge between your data types and your UI — always keep it in sync with `types.json`
- Types are the gateway to persistent storage on the backend
- For a full reference on the `types.json` format and its field definitions, see the official documentation at [https://github.com/tribe-framework/types.json](https://github.com/tribe-framework/types.json)

---

## EmberJS

### Ember-Tribe Development Guide

#### Required File Outputs

Make separate, complete code files for each category:

#### Example installer.sh

```bash
npm i chart.js
npm i lodash
ember g route files
ember g controller files
ember g component file-card --strict
ember g helper format-date
ember g modifier tooltip
ember g service visualization-builder
```

#### Default styling

Following is the default style that comes with tribe. Use the app.scss file for all style code. Change this based on your design styling requirements. Vite compiles it through `sass`, and `vite.config.mjs` silences Bootstrap's Sass deprecation warnings.

```app/styles/app.scss
@import url("https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;1,100;1,200;1,300;1,400;1,500;1,600;1,700&display=swap");

$font-family-sans-serif: "IBM Plex Mono", serif !default;
$display-font-family: "IBM Plex Mono", serif !default;

$primary: #000000 !default;
$secondary: #cccccc !default;
$success: #00ff00 !default;
$info: #0000ff !default;
$warning: #ffff00 !default;
$danger: #ff0000 !default;
$light: #eeeeee !default;
$dark: #333333 !default;

$enable-rounded: false !default;
$enable-negative-margins: true !default;
$enable-cssgrid: true !default;

$spacer: 1rem !default;
$spacers: (
  0: 0,
  1: $spacer * 0.25,
  2: $spacer * 0.5,
  3: $spacer,
  4: $spacer * 1.5,
  5: $spacer * 3,
  6: $spacer * 4.5,
  7: $spacer * 6,
  8: $spacer * 7.5,
  9: $spacer * 9,
  10: $spacer * 12,
) !default;

@import "bootstrap/scss/bootstrap";
@import "animate.css/animate";
```

#### Default application structure

```app/templates/application.gjs
import { pageTitle } from 'ember-page-title';

<template>
  {{pageTitle "Your Application Name"}}
  {{outlet}}
</template>
```

```app/routes/application.js
import Route from '@ember/routing/route';
import 'bootstrap';
import { service } from '@ember/service';
import { action } from '@ember/object';

export default class ApplicationRoute extends Route {
  @service types;

  async beforeModel() {
    await this.types.fetchAgain();
  }

  @action
  didTransition() {
    setTimeout(() => {
      document.querySelector('#loading').classList.add('d-none');
    }, 50);
  }

  @action
  willTransition() {
    document.querySelector('#loading').classList.remove('d-none');
  }
}
```

The `#loading` overlay lives in `index.html`, next to the FontAwesome 7 CDN links and the web app manifest.

**Application Extension Guidelines:**

- Extend when adding global navigation components
- Include shared modals or dropdowns
- Add application-wide notification systems
- Insert global loading states or overlays

---

### EmberData Integration

ember-tribe automatically generates models from backend track definitions through the `types` service. On boot, `types.fetchAgain()` requests the `webapp` record and registers one model per type, each with `slug` and `modules` attributes. The application adapter points to `TRIBE_API_URL/api.php` with the `TRIBE_API_KEY` bearer token, and the adapter and serializer convert model names and keys to underscore notation.

#### Data Access Patterns

EmberData operations always use a "modules" key for field access, except for `.id` and `.slug` properties. All field names from backend storage use underscore notation: `modules.any_field`.

```javascript
// Accessing track data
let post = await this.store.findRecord('post', 1);
console.log(post.id); // Direct property
console.log(post.slug); // Direct property
console.log(post.modules.title); // Field access
console.log(post.modules.content_privacy); // Universal field
```

#### Query Operations

```javascript
// Complex queries
this.store.query('post', {
  modules: { status: 'published' }, // AND conditions
  filter: { category: 'tech' }, // OR conditions
  sort: 'title,-created_date', // Sort (- for desc)
  page: { offset: 0, limit: 10 }, // Pagination
  show_public_objects_only: false, // Include drafts
});
```

#### `modules` vs `filter`: AND vs OR Queries

When querying records, `modules` and `filter` serve distinct purposes that map directly to how the backend constructs its SQL or query logic.

**`modules`** applies **AND** logic: every key-value pair in the object must match for a record to be included. Use this when you want to narrow results to records that simultaneously satisfy all of the given conditions — for example, posts that are both `published` and belong to a specific `author_id`.

**`filter`** applies **OR** logic: a record is included if it matches _any_ of the key-value pairs. Use this when you want to broaden results across multiple values of a field — for example, items whose `category` is either `tech` or `design`.

The two can be combined in the same query. For instance, to find all published posts that are tagged as either `news` or `feature`:

```javascript
this.store.query('post', {
  modules: { status: 'published' }, // must be published
  filter: { tag: 'news', section: 'feature' }, // tagged news OR in feature section
});
```

Always prefer expressing these constraints via `modules` and `filter` over post-processing results in JavaScript — the backend handles this far more efficiently.

Smart use of EmberData can significantly reduce size of the codebase. Make sure you take advantage of that.

**Universal Default Module:**
All objects include: `"content_privacy": "string | public, private, pending, draft"`

**Single Record Operations:**

```javascript
// Find by ID or slug
this.store.findRecord('track', 30);
this.store.findRecord('track', 'some-slug-here');

// Access without network request (if already in store)
let post = this.store.peekRecord('post', 1);

// Usage pattern
this.store.findRecord('post', 1).then((post) => {
  // Access: post.id, post.slug, post.modules.<field_name>
});
```

**Multiple Records:**

```javascript
this.store
  .query('person', {
    modules: { name: 'Peter', location: 'delhi' }, //AND: both conditions must match
    /*
    filter: { name: 'Peter', location: 'delhi' } //OR: either condition can match
    sort: "location,-age,name", //minus for descending order of that field, default is -id
    page: { offset:0, limit:-1 }, //for pagination or smart uses, -1 means everything
    ignore_ids: [10,14] //excludes these IDs from results
    show_public_objects_only: false, //default = true, if set false results include content_privacy = drafts, private or pending
    */
  })
  .then((results) => {
    // Process results
  });
```

Prefer using backend (this.store.query) for search, filter and sort, over front-end JS functions to achieve the same thing. Avoid using this.store.findAll altogether, use this.store.query with page: { offset:0, limit:-1 } instead.

**CRUD Operations:**

```javascript
// Update
let post = await this.store.findRecord('post', 1);
post.modules.title = 'A new title';
await post.save(); // => PATCH request

// Delete
let post = this.store.peekRecord('post', 2);
post.destroyRecord(); // => DELETE request
```

---

### Route Generation

#### Route Creation

Make routes based on storylang.json route definitions:

```javascript
import Route from '@ember/routing/route';
import { service } from '@ember/service';

export default class FilesRoute extends Route {
  @service store;

  queryParams = {
    page: { refreshModel: true },
    search: { refreshModel: true },
  };

  async model(params) {
    return await this.store.query('json_file', {
      page: { offset: (params.page - 1) * 10, limit: 10 },
      modules: params.search ? { title: params.search } : {},
    });
  }
}
```

```app/templates/files.gjs
import FileCard from '../components/file-card';

<template>
  {{#each @model as |file|}}
    <FileCard @file={{file}} />
  {{/each}}
</template>
```

---

### Helper System

#### Global Helpers

Make helpers based on storylang.json helper requirements. Keep the `helper(function name([args]) {})` signature so that `node storylang` can read the arguments:

```javascript
// app/helpers/format-date.js
import { helper } from '@ember/component/helper';

export default helper(function formatDate([date, format = 'short']) {
  return new Intl.DateTimeFormat('en-US', {
    dateStyle: format,
  }).format(new Date(date));
});
```

#### Template Usage

```gjs
import formatDate from '../helpers/format-date';

<template>
  <span class="text-muted">
    {{formatDate @post.modules.created_date "medium"}}
  </span>
</template>
```

---

### Modifier System

#### DOM Interaction Modifiers

Make modifiers for specific DOM manipulation needs:

```javascript
// app/modifiers/tooltip.js
import { modifier } from 'ember-modifier';
import { Tooltip } from 'bootstrap';

export default modifier((element, [content]) => {
  const tooltip = new Tooltip(element, {
    title: content,
  });

  return () => tooltip.dispose();
});
```

```gjs
import tooltip from '../modifiers/tooltip';

<template>
  <button type="button" class="btn btn-primary" {{tooltip "Save changes"}}>Save</button>
</template>
```

#### Writing Helpers

Helper functions are JavaScript functions callable from Ember templates that perform computations or operations beyond basic template syntax, keeping templates clean while adding dynamic functionality.

**Local Helpers:**

- Defined as methods within component classes, or as plain functions in the same `.gjs` file
- Scoped to specific component
- Class methods are called with `this.` prefix in templates

```gjs
// app/components/user-card.gjs
import Component from '@glimmer/component';

export default class UserCard extends Component {
  formatName = (firstName, lastName) =>
    `${firstName} ${lastName}`.toUpperCase();

  <template>
    <h2>{{this.formatName @user.modules.first_name @user.modules.last_name}}</h2>
  </template>
}
```

**Global Helpers:**

- Defined in `app/helpers/` folder as separate files
- Imported into each `.gjs` file that uses them
- Called by their imported identifier

```javascript
// app/helpers/format-currency.js
export default function formatCurrency(amount, currency = 'USD') {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: currency,
  }).format(amount);
}
```

```gjs
import formatCurrency from '../helpers/format-currency';

<template>
  <span>{{formatCurrency @item.modules.price "EUR"}}</span>
</template>
```

**Helper Features:**

- Support positional arguments: `{{helper arg1 arg2}}`
- Support named arguments: `{{helper arg1 key=value}}`
- Can be nested: `{{outerHelper (innerHelper @value)}}`
- Built-in helpers available: `{{get}}`, `{{concat}}`, `{{let}}`, `{{array}}`, `{{hash}}`
- Addon helpers are imported the same way, e.g. `import { eq, and, not } from 'ember-truth-helpers';`

**Usage Guidelines:**

- Local: Component-specific logic, simple transformations
- Global: Reusable functionality across multiple components (formatting, calculations)

#### Component Architecture & Principle of Substitution

Ember components should be thought of as templates that re-execute from scratch whenever data changes. Write templates that produce correct output for any given input; Ember efficiently updates only what has changed.

**Template Patterns:**

```gjs
<template>
  <article title={{@article.modules.title}}>
    <header><h1>{{@article.modules.title}}</h1></header>
    <section>{{@article.modules.body}}</section>
  </article>
</template>
```

**Dynamic Updates:**

- Text and Attributes: Use `{{}}` syntax for automatic DOM updates
- Conditional Logic: Use helpers for conditional attributes

```gjs
<template>
  <div class={{if @user.modules.is_admin "superuser" "standard"}}>
    Welcome to my app.
  </div>
</template>
```

**Event Handling:**
Use `{{on}}` element modifier for event handlers:

```gjs
import Component from '@glimmer/component';
import { action } from '@ember/object';
import { tracked } from '@glimmer/tracking';
import { on } from '@ember/modifier';

export default class CounterComponent extends Component {
  @tracked count = 0;

  @action
  increment() {
    this.count++;
  }

  <template>
    <button type="button" {{on "click" this.increment}}>+</button>
  </template>
}
```

#### Component Communication & Modifiers

**Design Pattern:**

1. Component manages state
2. Modifiers handle DOM interactions
3. Separation enables better reusability and testing

**Complex Interaction Example:**

```gjs
// app/components/song-player.gjs
import Component from '@glimmer/component';
import { action } from '@ember/object';
import { tracked } from '@glimmer/tracking';
import { on } from '@ember/modifier';
import playWhen from '../modifiers/play-when';

export default class SongPlayer extends Component {
  @tracked isPlaying = false;

  @action
  play() {
    this.isPlaying = true;
  }

  @action
  pause() {
    this.isPlaying = false;
  }

  <template>
    <audio src={{@song.modules.src_url}} {{playWhen this.isPlaying}} />
    <button type="button" {{on "click" this.play}}>Play</button>
    <button type="button" {{on "click" this.pause}}>Pause</button>
  </template>
}
```

```javascript
// app/modifiers/play-when.js
import { modifier } from 'ember-modifier';

export default modifier((element, [isPlaying]) => {
  if (isPlaying) {
    element.play();
  } else {
    element.pause();
  }
});
```

**Modifier Forwarding:**
Modifiers applied to components pass through via `...attributes`:

```gjs
<template>
  <Tooltip {{customModifier}} />
</template>

// Forwards to:
<template>
  <div ...attributes>...</div>
</template>
```

#### Services

Services are Ember objects that persist for the entire application duration, providing shared state or persistent connections across different parts of your app.

**Service Definition:**

```javascript
// app/services/shopping-cart.js
import { TrackedArray } from 'tracked-built-ins';
import Service from '@ember/service';

export default class ShoppingCartService extends Service {
  items = new TrackedArray([]);

  add(item) {
    this.items.push(item);
  }

  remove(item) {
    this.items.splice(this.items.indexOf(item), 1);
  }

  empty() {
    this.items.splice(0, this.items.length);
  }
}
```

**Service Access:**

```javascript
import Component from '@glimmer/component';
import { service } from '@ember/service';

export default class CartContentsComponent extends Component {
  // Loads service from: app/services/shopping-cart.js
  @service shoppingCart;
}
```

---

### Services Integration

Make services based on storylang.json service definitions:

```javascript
// app/services/visualization-builder.js
import Service from '@ember/service';
import { tracked } from '@glimmer/tracking';
import { service } from '@ember/service';

export default class VisualizationBuilderService extends Service {
  @service store;
  @tracked supportedTypes = ['network', 'tree', 'sankey'];

  buildVisualization(files, type, config) {
    // Service logic implementation
  }
}
```

---

### Component Architecture

#### Component Structure

Each component is one `.gjs` file holding the class and its `<template>`:

```gjs
// app/components/file-card.gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { action } from '@ember/object';
import { service } from '@ember/service';
import { on } from '@ember/modifier';

export default class FileCardComponent extends Component {
  @service store;
  @tracked isSelected = false;

  @action
  toggleSelection() {
    this.isSelected = !this.isSelected;
  }

  <template>
    <div
      class="card {{if this.isSelected 'border-primary'}}"
      {{on "click" this.toggleSelection}}
    >
      <div class="card-body">
        <h5 class="card-title">{{@file.modules.title}}</h5>
        <p class="card-text">{{@file.modules.description}}</p>
      </div>
    </div>
  </template>
}
```

Template-only components export a bare `<template>`:

```gjs
// app/components/file-badge.gjs
<template>
  <span class="badge text-bg-secondary">{{@file.modules.content_privacy}}</span>
</template>
```

---

### Forms and Input Fields

#### File upload javascript example

```javascript
import ENV from '<your-application-name>/config/environment';

@action
async uploadFile(file) {
  try {
    const response = await file.upload(ENV.TribeENV.API_URL + '/uploads.php');
    response.json().then(async (data) => {
      if (data.status == 'success') {
        //data.file.name
        //data.file.mime
        //data.file.url
        //if mime type is an image, following converted sizes are also available
          //data.file.xl.url
          //data.file.lg.url
          //data.file.md.url
          //data.file.sm.url
          //data.file.xs.url
      } else if (data.status == 'error') {
        alert(data.error_message);
      }
    });
  } catch (error) {
    file.state = 'aborted';
  }
}
```

#### Input and Textarea fields

Use Ember's built-in `<Input>` component instead of a raw `<input>` tag — it automatically updates bound state via `@value`. Import `Input` and `Textarea` from `@ember/component`.

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { Input } from '@ember/component';

export default class ExampleComponent extends Component {
  @tracked name = '';
  @tracked isReadOnly = false;

  <template>
    <div class="mb-3">
      <label for="input-name" class="form-label">Name:</label>
      <Input
        id="input-name"
        class="form-control"
        @type="text"
        @value={{this.name}}
        disabled={{this.isReadOnly}}
        maxlength="50"
        placeholder="Enter your name"
      />
    </div>
  </template>
}
```

The shorter examples below show only the imports and the `<template>` block. Place them inside a class-backed component that defines the referenced `this.*` properties.

```gjs
import { Input } from '@ember/component';
import { on } from '@ember/modifier';

<template>
  <div class="form-check mb-3">
    <Input
      id="admin-checkbox"
      class="form-check-input"
      @type="checkbox"
      @checked={{this.isAdmin}}
      {{on "input" this.validateRole}}
    />
    <label for="admin-checkbox" class="form-check-label">Is Admin?</label>
  </div>
</template>
```

```gjs
import { Textarea } from '@ember/component';

<template>
  <div class="mb-3">
    <label for="user-comment" class="form-label">Comment:</label>
    <Textarea
      id="user-comment"
      class="form-control"
      @value={{this.userComment}}
      rows="6"
    />
  </div>
</template>
```

**Key rules for `<Input>` and `<Textarea>`:**

- `@value`, `@type`, and `@checked` must be passed as **arguments** (with `@`).
- Use the `{{on}}` modifier for event handling (e.g. `{{on "input" this.handler}}`).
- Bootstrap styles `form-control` correctly when `disabled` is present

#### ember-power-select example

`ember-power-select` is the recommended way to implement searchable, single, and multi-select dropdowns in ember-tribe. It is pre-installed and works alongside Bootstrap 5.x. Use it wherever a native `<select>` would be insufficient — e.g. when you need search/filter, async options, or multi-select.

**Single select (Bootstrap-compatible wrapper):**

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { action } from '@ember/object';
import PowerSelect from 'ember-power-select/components/power-select';

export default class ExampleComponent extends Component {
  @tracked selectedCategory = null;

  categories = [
    { id: 1, name: 'Design' },
    { id: 2, name: 'Engineering' },
    { id: 3, name: 'Marketing' },
  ];

  @action
  handleCategoryChange(category) {
    this.selectedCategory = category;
  }

  <template>
    <div class="mb-3">
      <label class="form-label">Assign Category:</label>
      <div class="form-control p-0 border-0">
        <PowerSelect
          @options={{this.categories}}
          @selected={{this.selectedCategory}}
          @onChange={{this.handleCategoryChange}}
          @placeholder="Select a category"
          as |category|
        >
          {{category.name}}
        </PowerSelect>
      </div>
    </div>
  </template>
}
```

**Multi-select variant** (template block of a class-backed component):

```gjs
import PowerSelectMultiple from 'ember-power-select/components/power-select-multiple';

<template>
  <div class="mb-3">
    <label class="form-label">Assign Tags:</label>
    <div class="form-control p-0 border-0">
      <PowerSelectMultiple
        @options={{this.availableTags}}
        @selected={{this.selectedTags}}
        @onChange={{this.handleTagsChange}}
        @placeholder="Select tags"
        as |tag|
      >
        {{tag.label}}
      </PowerSelectMultiple>
    </div>
  </div>
</template>
```

**Async options loaded from the store** (template block of a class-backed component):

```gjs
import PowerSelect from 'ember-power-select/components/power-select';

<template>
  <div class="mb-3">
    <label class="form-label">Select Project:</label>
    <div class="form-control p-0 border-0">
      <PowerSelect
        @options={{this.projects}}
        @selected={{this.selectedProject}}
        @onChange={{this.handleProjectChange}}
        @searchField="name"
        @placeholder="Search projects..."
        as |project|
      >
        {{project.modules.name}}
      </PowerSelect>
    </div>
  </div>
</template>
```

**Key rules for `<PowerSelect>`:**

- `@options`, `@selected`, and `@onChange` are always required arguments.
- Use `@searchField` to specify which object property drives the built-in search filter.
- For multi-select, use `<PowerSelectMultiple>` — the `@onChange` callback receives the full updated array, so assign it directly to your tracked property.

---

### Rendering Editor.js Content

Fields saved by Editor.js hold JSON with a `blocks` array. The preinstalled `editorjs` component renders `paragraph`, `header`, `list`, `table`, `quote`, `image` and `raw` blocks with Bootstrap classes:

```gjs
import Editorjs from '../components/editorjs';

<template>
  <Editorjs @jsondata={{@model.modules.content}} />
</template>
```

---

### Rendering File Fields

Junction's `csv-file`, `html-file` and `md-file` fields each store one file object with a `url`. The preinstalled components take that object, or a URL string, as `@file`. Relative URLs resolve against `TRIBE_API_URL` through the `file-url` helper.

```gjs
import CsvFile from '../components/csv-file';
import HtmlFile from '../components/html-file';
import MdFile from '../components/md-file';

<template>
  <CsvFile @file={{@model.modules.data_csv}} />
  <HtmlFile @file={{@model.modules.embed_html}} @height="80vh" />
  <MdFile @file={{@model.modules.notes_md}} />
</template>
```

- `CsvFile` renders a Bootstrap table with a search box that filters rows. The first row is the header unless `@noHeader={{true}}` is passed.
- `HtmlFile` renders a scrollable iframe with `sandbox="allow-scripts allow-same-origin"`. `@height` defaults to `75vh`.
- `MdFile` renders GitHub-flavoured Markdown with highlighted code, footnotes, KaTeX math (`$…$`, `$$…$$`), Mermaid diagrams (` ```mermaid `), emoji shortcodes and heading anchors. The HTML is sanitised with DOMPurify.
- `single-file` fields hold any file type and have no viewer. Read `url`, `name` and `mime` from the stored object.

---

### Real-time Messaging (Centrifugo)

Tribe includes a Centrifugo server for live updates. The channel rules, token issuing and server-side publishing are documented in the [tribe-core README](https://github.com/tribe-framework/tribe-core#real-time-messaging-centrifugo). This section covers the Ember side.

#### Setup

Install the Centrifugo JavaScript SDK:

```bash
npm install centrifuge
```

Add the connection URLs to `.env`:

```env
TRIBE_CENTRIFUGO_URL="wss://ws.domain.tld/connection/websocket"
TRIBE_CENTRIFUGO_TOKEN_URL="/socket-token.php"
```

They are available as `ENV.TribeENV.CENTRIFUGO_URL` and `ENV.TribeENV.CENTRIFUGO_TOKEN_URL`. Leave `TRIBE_CENTRIFUGO_TOKEN_URL` empty if the app uses only `public` channels.

#### Realtime Service

`app/services/realtime.js` holds one connection for the whole app:

```javascript
import Service from '@ember/service';
import { Centrifuge } from 'centrifuge';
import ENV from '<your-application-name>/config/environment';

const EVENTS = ['publication', 'subscribed', 'join', 'leave'];

export default class RealtimeService extends Service {
  client = null;

  connect() {
    if (!this.client) {
      const tokenUrl = ENV.TribeENV.CENTRIFUGO_TOKEN_URL;
      this.client = new Centrifuge(
        ENV.TribeENV.CENTRIFUGO_URL,
        tokenUrl ? { getToken: () => this.fetchToken(tokenUrl) } : {},
      );
      this.client.connect();
    }

    return this.client;
  }

  async fetchToken(tokenUrl) {
    const response = await fetch(tokenUrl, { method: 'POST' });

    if (response.status === 401 || response.status === 403) {
      return '';
    }

    if (!response.ok) {
      throw new Error(`Token request failed with status ${response.status}`);
    }

    return (await response.json()).token;
  }

  refresh() {
    if (this.client) {
      this.client.setToken('');
      this.client.disconnect();
      this.client.connect();
    }
  }

  subscribe(channel, { publication, presence } = {}) {
    const client = this.connect();
    const subscription =
      client.getSubscription(channel) ?? client.newSubscription(channel);
    const listeners = {};

    if (publication) {
      listeners.publication = (context) =>
        publication(context.data, context.info?.user ?? null);
    }

    if (presence) {
      const update = async () => presence(await this.presence(channel));
      listeners.subscribed = update;
      listeners.join = update;
      listeners.leave = update;
    }

    for (const [event, listener] of Object.entries(listeners)) {
      subscription.on(event, listener);
    }

    if (subscription.state === 'subscribed') {
      listeners.subscribed?.();
    } else {
      subscription.subscribe();
    }

    return () => {
      for (const [event, listener] of Object.entries(listeners)) {
        subscription.off(event, listener);
      }

      if (EVENTS.every((event) => subscription.listenerCount(event) === 0)) {
        client.removeSubscription(subscription);
      }
    };
  }

  async publish(channel, data) {
    const subscription = this.connect().getSubscription(channel);

    if (!subscription) {
      throw new Error(`Subscribe to ${channel} before publishing to it.`);
    }

    return subscription.publish(data);
  }

  async presence(channel) {
    const { clients } = await this.connect().getSubscription(channel).presence();
    return [...new Set(Object.values(clients).map((client) => client.user))];
  }

  willDestroy() {
    super.willDestroy(...arguments);
    this.client?.disconnect();
  }
}
```

- `connect()` opens the connection on first use. When `CENTRIFUGO_TOKEN_URL` returns `401` or `403`, the service connects anonymously.
- `subscribe()` returns a cleanup function. Several components can listen to the same channel, and the subscription is removed when the last one cleans up.
- `refresh()` reconnects with a fresh token. Call it after the user logs in or out.

#### Subscribe Modifier

`app/modifiers/subscribe.js` ties a subscription to an element's lifetime:

```javascript
import { modifier } from 'ember-modifier';

export default modifier((element, [realtime, channel], handlers) =>
  realtime.subscribe(channel, handlers),
);
```

Pass `publication` to receive messages and `presence` to receive the list of online user IDs.

#### Receiving Messages

`publication` receives the message data and the ID of the user who published it, or `null` for server messages. This feed loads each post that the server announces on `public:news`:

```gjs
import Component from '@glimmer/component';
import { service } from '@ember/service';
import { TrackedArray } from 'tracked-built-ins';
import subscribe from '../modifiers/subscribe';

export default class NewsFeed extends Component {
  @service realtime;
  @service store;
  posts = new TrackedArray([]);

  addPost = async ({ id }) => {
    this.posts.unshift(await this.store.findRecord('post', id));
  };

  <template>
    <ul
      class="list-group"
      {{subscribe this.realtime "public:news" publication=this.addPost}}
    >
      {{#each this.posts as |post|}}
        <li class="list-group-item">{{post.modules.title}}</li>
      {{/each}}
    </ul>
  </template>
}
```

Subscribe to `user:#<id>` the same way to receive messages for the logged-in user.

#### Publishing Messages

Browsers can publish only to `room` channels, and only after subscribing. The sender receives its own message back, so the template does not add it separately:

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { action } from '@ember/object';
import { service } from '@ember/service';
import { on } from '@ember/modifier';
import { Input } from '@ember/component';
import { TrackedArray } from 'tracked-built-ins';
import subscribe from '../modifiers/subscribe';

export default class RoomChat extends Component {
  @service realtime;
  @tracked draft = '';
  messages = new TrackedArray([]);

  get channel() {
    return `room:${this.args.room}`;
  }

  receive = (data, user) => {
    this.messages.push({ text: data.text, user });
  };

  @action
  async send() {
    await this.realtime.publish(this.channel, { text: this.draft });
    this.draft = '';
  }

  <template>
    <div {{subscribe this.realtime this.channel publication=this.receive}}>
      <ul class="list-group mb-3">
        {{#each this.messages as |message|}}
          <li class="list-group-item">
            <strong>{{message.user}}</strong>
            {{message.text}}
          </li>
        {{/each}}
      </ul>
      <div class="input-group">
        <Input class="form-control" @value={{this.draft}} />
        <button class="btn btn-primary" type="button" {{on "click" this.send}}>
          Send
        </button>
      </div>
    </div>
  </template>
}
```

#### Showing Who Is Online

`presence` receives the list of online user IDs when the subscription starts and again whenever someone joins or leaves:

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { service } from '@ember/service';
import subscribe from '../modifiers/subscribe';

export default class OnlineUsers extends Component {
  @service realtime;
  @tracked users = [];

  setUsers = (users) => {
    this.users = users;
  };

  <template>
    <span
      class="badge text-bg-success"
      {{subscribe this.realtime "presence:site" presence=this.setUsers}}
    >
      {{this.users.length}} online
    </span>
  </template>
}
```

`room` channels also support presence, so one element can pass both `publication` and `presence`.

#### Logged-in Users

`room`, `user` and `presence` channels need a token for the current user. Only a full API key can request one, and a full API key must never reach the browser, so the app's PHP side requests the token. Save this as `public/socket-token.php`, which the build copies next to `index.php`:

```php
<?php
require __DIR__ . '/_init.php';

header('Content-Type: application/json');
header('Cache-Control: no-store');

$user = currentUserId();

if ($user === null) {
    http_response_code(401);
    echo json_encode(['error' => 'Not logged in.']);
    exit;
}

$curl = curl_init(rtrim($_ENV['TRIBE_SERVER_API_URL'], '/') . '/socket.php');

curl_setopt_array($curl, [
    CURLOPT_POST           => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT        => 5,
    CURLOPT_HTTPHEADER     => [
        'Content-Type: application/json',
        'Authorization: Bearer ' . $_ENV['TRIBE_SERVER_API_KEY'],
    ],
    CURLOPT_POSTFIELDS     => json_encode(['user' => (string) $user]),
]);

$body   = curl_exec($curl);
$status = curl_getinfo($curl, CURLINFO_RESPONSE_CODE);
curl_close($curl);

if ($status !== 200) {
    http_response_code(502);
    echo json_encode(['error' => 'Tribe did not issue a token.']);
    exit;
}

echo $body;
```

- Replace `currentUserId()` with the app's own login check. It must return the logged-in user's ID, or `null`.
- Set `TRIBE_SERVER_API_URL` and `TRIBE_SERVER_API_KEY` in the `.env` file that `_init.php` loads. Use a full API key without whitelisted domains. Only `TribeENV` values are built into the browser bundle, so these two stay on the server.
- A misconfigured key returns `502` rather than `401`, so the service keeps retrying instead of silently treating the user as logged out.

After login and logout, call `this.realtime.refresh()`. Subscriptions that were denied while the visitor was anonymous are not retried, so render components that use `room`, `user` or `presence` channels only for logged-in users.

#### Local Development

The Vite dev server does not run PHP, and its origin is not in Centrifugo's allowed list. Set `ALLOW_ALL_CONNECTIONS_DANGEROUSLY=true` in Tribe's `.env`, run `docker compose up -d`, and point the app at the local ports:

```env
TRIBE_CENTRIFUGO_URL="ws://localhost:12008/connection/websocket"
TRIBE_CENTRIFUGO_TOKEN_URL="http://localhost:12000/socket.php"
```

In this mode, `socket.php` issues a token for the user `tribe` to every request.

---

### Deploying to Junction (Self-Hosted)

After building your Ember app, run `php-dist` to prepare the `dist/` folder for PHP middleware:

```bash
vite build
node php-dist
```

This reads `dist/index.html`, injects PHP includes (`_init.php`, `_head.php`, `_head_footer.php`, `_body_footer.php`), strips `<title>` and `<meta name="description">`, and writes `dist/index.php`. The PHP files come from `public/`, and `public/composer.json` declares their dependencies (`tribe/core`, `vlucas/phpdotenv` and others).

You can then upload the `dist/` folder to [Junction (open source)](http://localhost:12002) and view your app at **http://localhost:12004**.

---

# License

This project is licensed under the [GNU GPL v3 License](LICENSE.md).