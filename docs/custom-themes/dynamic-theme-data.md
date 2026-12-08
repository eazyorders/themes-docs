---
sidebar_position: 5
---

# Dynamic Theme Data

:::info These docs moved
The theme docs are now on the EasyOrders developer docs, with the apps and APIs: **[https://developers-docs.easyorders.ai/themes/dynamic-theme-data](https://developers-docs.easyorders.ai/themes/dynamic-theme-data)**. This page is no longer updated.
:::

Dynamic theme data lets merchants customize your theme without touching code. You define schemas — **`schema.json`** (store-wide), optional **`product-data-schema.json`** (per product), and **`section_schema`** in custom home blocks — and merchants fill values through the admin panel.

## How It Works

```
schema.json (you write)
    ↓
Home builder theme settings renders a settings form from the schema
    ↓
Merchant fills in values → stored as theme_data
    ↓
Every Liquid template receives {{ theme_data.your_key }}
```

1. You define the schema in `schema.json` — an array of field definitions.
2. The admin panel generates a settings form from your schema.
3. Merchants fill in the form (colors, text, toggles, repeatable items, etc.).
4. The values are stored as `theme_data` — a flat key-value object.
5. Every Liquid section template automatically receives `theme_data` in its render context.

### Where values appear in Liquid

| Schema file | Merchant UI | Liquid variable | Available in |
| ----------- | ----------- | --------------- | ------------ |
| `schema.json` | Theme settings (global fields) | `theme_data` | **All** section templates |
| `home-sections/*/config.json` → `section_schema` | Home builder (per custom block instance) | `section_data` | **Custom home section** templates only |
| `product-data-schema.json` | Product edit → Theme data | `product_theme_data` | **Product detail page** section templates (current product) |
| `product-data-schema.json` | Product edit → Theme data | `product.product_theme_data` | **Product listing** section templates (`featured-products`, `list-products`, `home-products-grid`, `products-grid`, `related-products`) inside `{% for product in products %}` |

---

## Schema Field Types

Your `schema.json` is an array of field objects. Each field has a `name`, `type`, `description`, and optional `default`. On **root-level** entries only, you may also set an optional **`group`** string to visually batch consecutive fields in the theme settings UI (see [Optional editor grouping](#optional-editor-grouping-group) below).

### Optional editor grouping (`group`)

You may add an optional string property **`group`** to any field in the **root** `schema.json` array. It does **not** change how data is stored: `theme_data` stays a flat object keyed only by each field's `name`. The `group` value is **never** written to `theme_data` and is **not** available in Liquid.

In the theme settings panel, **consecutive** root-level fields that share the same non-empty `group` string are shown inside **one collapsible accordion** (the header title is the `group` text; merchants can expand or collapse it).

**Rules:**

1. **Order:** The builder walks the root array from top to bottom. Only **adjacent** fields with the **same** `group` appear in the same block. If another field sits between two fields that use the same label, they form **separate** blocks.
2. **Root only:** Do **not** put `group` on definitions inside an `object_array`'s `fields` array — those inner row editors stay a flat list; `group` there is ignored.
3. **Unique `name`:** Each setting still needs a distinct `name` across the whole schema; `group` is only a display label, not a namespace.
4. **Whole `object_array`:** You may set `group` on the **`object_array` field itself** in the root array so that entire control groups with neighboring root fields that use the same `group` string.

**Example:**

```json
[
  {
    "name": "hero_title",
    "type": "string",
    "description": "Hero heading",
    "default": "Welcome",
    "group": "Hero"
  },
  {
    "name": "hero_image",
    "type": "image",
    "description": "Hero image",
    "default": "",
    "group": "Hero"
  },
  {
    "name": "footer_note",
    "type": "string",
    "description": "Small print in footer",
    "default": "",
    "group": "Footer"
  }
]
```

Merchants see two accordions ("Hero" and "Footer"), each expandable/collapsible. In Liquid you still use `theme_data.hero_title`, `theme_data.hero_image`, and `theme_data.footer_note`.

The same optional `group` applies to **root** entries in **`section_schema`** for custom home sections (`config.json` under `home-sections/`); values remain flat on `section_data`.

### Primitive Fields

| Type       | Renders As     | Value                                |
| ---------- | -------------- | ------------------------------------ |
| `string`   | Text input     | `string`                             |
| `number`   | Number input   | `number`                             |
| `color`    | Color picker   | `string` (hex, e.g. `"#1A1A2E"`)     |
| `boolean`  | Toggle switch  | `true` / `false`                     |
| `checkbox` | Checkbox       | `true` / `false`                     |
| `image`    | Image uploader | `string` (URL of the uploaded image) |
| `video`    | Video uploader | `string` (URL of the uploaded video) |

```json
{
  "name": "hero_headline",
  "type": "string",
  "default": "Welcome to Our Store",
  "description": "Hero headline text"
}
```

```json
{
  "name": "font_size_base",
  "type": "number",
  "default": 16,
  "description": "Base font size in px"
}
```

```json
{
  "name": "color_primary",
  "type": "color",
  "default": "#1A1A2E",
  "description": "Primary brand color"
}
```

```json
{
  "name": "hero_show_overlay",
  "type": "boolean",
  "default": true,
  "description": "Show dark overlay on hero image"
}
```

```json
{
  "name": "hero_background_image",
  "type": "image",
  "default": "",
  "description": "Hero background image"
}
```

The merchant sees an image upload area with drag-and-drop support and a live preview. The stored value is a plain URL string — use it in Liquid exactly like any other string field:

```liquid
{% if theme_data.hero_background_image != blank %}
  <img src="{{ theme_data.hero_background_image }}" alt="Hero" />
{% endif %}
```

```json
{
  "name": "hero_background_video",
  "type": "video",
  "default": "",
  "description": "Hero background video"
}
```

The merchant sees a video upload area with drag-and-drop support and a preview player. The stored value is a plain URL string — use it in Liquid like any other string field:

```liquid
{% if theme_data.hero_background_video != blank %}
  <video src="{{ theme_data.hero_background_video }}" autoplay muted playsinline loop></video>
{% endif %}
```

### Select Field

A dropdown with predefined options. The value is a single string.

```json
{
  "name": "color_scheme",
  "type": "select",
  "default": "light",
  "options": [
    { "label": "Light", "value": "light" },
    { "label": "Dark", "value": "dark" },
    { "label": "System default", "value": "system" }
  ],
  "description": "Base color scheme"
}
```

### Multi-Select Field

A multi-select dropdown. The value is an array of strings.

```json
{
  "name": "product_badge_types",
  "type": "multi_select",
  "default": ["sale", "new"],
  "options": [
    { "label": "Sale", "value": "sale" },
    { "label": "New arrival", "value": "new" },
    { "label": "Bestseller", "value": "bestseller" },
    { "label": "Low stock", "value": "low_stock" },
    { "label": "Sold out", "value": "sold_out" }
  ],
  "description": "Active product badge types"
}
```

### Entity Multi-Select Fields (Products / Categories / Pages)

Three special multi-select types let merchants pick **store entities** — products, categories, or simple pages — from a searchable list. The settings form renders a debounced search input, a reorderable list of chosen items, and a remove button per item. The merchant can:

- Search the catalog as they type (server-side, paginated)
- Add multiple items
- Reorder items with up / down buttons
- Remove items individually

| Field type              | Renders As                   | Value                     | Searches In     |
| ----------------------- | ---------------------------- | ------------------------- | --------------- |
| `product_multi_select`  | Searchable products picker   | `string[]` (product IDs)  | `/products`     |
| `category_multi_select` | Searchable categories picker | `string[]` (category IDs) | `/categories`   |
| `page_multi_select`     | Searchable pages picker      | `string[]` (page IDs)     | `/simple-pages` |

The stored value is **always a flat array of string IDs in the merchant's chosen order** — no names, slugs, thumbnails, or any other entity data. The theme author is responsible for fetching the entity records and mapping the IDs to whatever data their template needs (see [Resolving IDs in templates](#resolving-ids-in-templates) below).

:::tip
When you resolve those IDs in the **browser** (e.g. Pattern B with `fetch`), handle **loading** (placeholders, skeletons, or reserved space so the layout does not jump) and **errors** (network failures, non-OK responses, empty or unexpected payloads) not only the happy path.
:::

```json
{
  "name": "featured_product_ids",
  "type": "product_multi_select",
  "description": "Featured products (homepage)"
}
```

```json
{
  "name": "footer_category_ids",
  "type": "category_multi_select",
  "description": "Categories shown in footer"
}
```

```json
{
  "name": "footer_page_ids",
  "type": "page_multi_select",
  "description": "Pages linked from footer"
}
```

:::info
These three field types do **not** accept `default`, `options`, `min`, or `max`. They always start as an empty array and have no upper limit on how many items can be selected — slice or paginate inside your Liquid template if you need to cap how many items render.
:::

### Entity Single-Select Fields (Products / Categories / Pages) {#entity-single-select-fields-products--categories--pages}

Three **single-select** types reference the same store entities as the multi-select pickers, but the merchant picks **at most one** product, category, or page. The control is a searchable combobox (server-side search, same endpoints as the multi-select types), supports clearing the selection, and stores a **single string ID** — not an array.

| Field type               | Renders As                     | Value                      | Searches In     |
| ------------------------ | ------------------------------ | -------------------------- | --------------- |
| `product_single_select`  | Searchable product picker      | `string` (one product ID)  | `/products`     |
| `category_single_select` | Searchable category picker     | `string` (one category ID) | `/categories`   |
| `page_single_select`     | Searchable simple-pages picker | `string` (one page ID)     | `/simple-pages` |

When nothing is selected, the value is an **empty string** (`""`). There is still no embedded title, slug, or image — resolve the ID in Liquid or in `script.js` the same way as for multi-select (see [Resolving IDs in Templates](#resolving-ids-in-templates)).

```json
{
  "name": "hero_product_id",
  "type": "product_single_select",
  "description": "Product highlighted in hero"
}
```

```json
{
  "name": "promo_category_id",
  "type": "category_single_select",
  "description": "Category linked from promo strip"
}
```

```json
{
  "name": "legal_page_id",
  "type": "page_single_select",
  "description": "Simple page opened from footer link"
}
```

:::info
Like the entity multi-select types, these three do **not** accept `default`, `options`, `min`, or `max`. The stored value starts as `""` until the merchant chooses an entity (or stays empty if they clear the field).
:::

#### Resolving IDs in Templates

`theme_data` contains either an **array of IDs** (multi-select) or a **single ID string** (single-select) for the fields the merchant configured. To render names, prices, thumbnails, etc., resolve the IDs against the data your section already receives, or fetch them client-side from your `script.js`.

##### Pattern A — Filter from data already in scope

Sections like `featured-products`, `list-products`, and `home-products-grid` already receive a `products` array. You can pick out the merchant's selection in pure Liquid:

```liquid
{% comment %} Render only the products the merchant featured, in their chosen order {% endcomment %}
{% for fid in theme_data.featured_product_ids %}
  {% assign featured = products | where: "id", fid | first %}
  {% if featured %}
    <a href="/products/{{ featured.slug }}" class="product-card">
      <img src="{{ featured.thumb }}" alt="{{ featured.name }}" />
      <p>{{ featured.name }}</p>
      <span>{{ featured.price }} {{ currency }}</span>
    </a>
  {% endif %}
{% endfor %}
```

##### Pattern B — Print IDs and hydrate via `script.js`

When the section doesn't receive the entity in its template variables (or you want to fetch at runtime), print the IDs as a JSON list and hydrate from your `script.js` using the **Easy Orders API**:

```liquid
<div
  class="featured-products"
  data-product-ids='[{% for id in theme_data.featured_product_ids %}"{{ id }}"{% unless forloop.last %},{% endunless %}{% endfor %}]'
></div>
```

```js
const API_BASE = "https://api.easy-orders.net/api/v1";

document.querySelectorAll(".featured-products").forEach(async (el) => {
  const ids = JSON.parse(el.dataset.productIds);
  if (ids.length === 0) return;
  const res = await fetch(
    `${API_BASE}/products?filter=id||$in||${ids.join(",")}&limit=${ids.length}`,
    { headers: { Accept: "application/json" } }
  );
  const body = await res.json();
  const data = Array.isArray(body) ? body : body.data ?? [];
  // render `data` into `el`, preserving the merchant's order
});
```

:::tip
Always preserve the merchant's order when rendering — the array order is the display order they configured in the builder.
:::

For a **single** ID, call the same endpoints as for multi-select (for example `filter=id||$in||${id}` with one ID) or read a `data-*` attribute in `script.js` and skip fetching when it is empty.

### Object Array Field

A repeatable group of fields. Merchants can add, remove, and reorder items. Each item is an object with its own fields — primitive, select, multi-select, the [entity multi-select](#entity-multi-select-fields-products--categories--pages) types, and the [entity single-select](#entity-single-select-fields-products--categories--pages) types are all allowed inside. Nested `object_array` fields are not supported.

You may set **`group`** on the **`object_array` field itself** when it appears in the root schema (to visually group that whole control with adjacent root fields). Do **not** add `group` to individual definitions inside **`fields`** — inner row editors do not use grouping.

```json
{
  "name": "hero_slides",
  "type": "object_array",
  "description": "Hero slides",
  "fields": [
    {
      "name": "image",
      "type": "image",
      "default": "",
      "description": "Slide background image"
    },
    {
      "name": "title",
      "type": "string",
      "default": "",
      "description": "Slide headline"
    },
    {
      "name": "overlay_opacity",
      "type": "number",
      "default": 40,
      "description": "Overlay darkness (0–100)"
    },
    {
      "name": "text_color",
      "type": "color",
      "default": "#FFFFFF",
      "description": "Slide text color"
    },
    {
      "name": "enabled",
      "type": "boolean",
      "default": true,
      "description": "Enable this slide"
    },
    {
      "name": "cta_style",
      "type": "select",
      "default": "filled",
      "options": [
        { "label": "Filled", "value": "filled" },
        { "label": "Outline", "value": "outline" },
        { "label": "Text only", "value": "text" }
      ],
      "description": "CTA button style"
    },
    {
      "name": "show_on_devices",
      "type": "multi_select",
      "default": ["desktop", "mobile"],
      "options": [
        { "label": "Desktop", "value": "desktop" },
        { "label": "Tablet", "value": "tablet" },
        { "label": "Mobile", "value": "mobile" }
      ],
      "description": "Show this slide on"
    }
  ]
}
```

---

## Complete Example: schema.json

Here is a full `schema.json` demonstrating every field type:

```json
[
  {
    "name": "hero_headline",
    "type": "string",
    "default": "Welcome to Our Store",
    "description": "Hero headline text"
  },
  {
    "name": "hero_background_image",
    "type": "image",
    "default": "",
    "description": "Hero background image"
  },
  {
    "name": "font_size_base",
    "type": "number",
    "default": 16,
    "description": "Base font size in px"
  },
  {
    "name": "color_primary",
    "type": "color",
    "default": "#1A1A2E",
    "description": "Primary brand color"
  },
  {
    "name": "hero_show_overlay",
    "type": "boolean",
    "default": true,
    "description": "Show dark overlay on hero image"
  },
  {
    "name": "color_scheme",
    "type": "select",
    "default": "light",
    "options": [
      { "label": "Light", "value": "light" },
      { "label": "Dark", "value": "dark" },
      { "label": "System default", "value": "system" }
    ],
    "description": "Base color scheme"
  },
  {
    "name": "product_badge_types",
    "type": "multi_select",
    "default": ["sale", "new"],
    "options": [
      { "label": "Sale", "value": "sale" },
      { "label": "New arrival", "value": "new" },
      { "label": "Bestseller", "value": "bestseller" }
    ],
    "description": "Active product badge types"
  },
  {
    "name": "featured_product_ids",
    "type": "product_multi_select",
    "description": "Featured products (homepage hero)"
  },
  {
    "name": "footer_category_ids",
    "type": "category_multi_select",
    "description": "Categories shown in footer"
  },
  {
    "name": "footer_page_ids",
    "type": "page_multi_select",
    "description": "Pages linked from footer"
  },
  {
    "name": "hero_product_id",
    "type": "product_single_select",
    "description": "Single product featured above the fold"
  },
  {
    "name": "promo_category_id",
    "type": "category_single_select",
    "description": "Category for promo banner link"
  },
  {
    "name": "legal_page_id",
    "type": "page_single_select",
    "description": "Legal / info page linked from footer"
  },
  {
    "name": "hero_slides",
    "type": "object_array",
    "description": "Hero slides",
    "fields": [
      {
        "name": "image",
        "type": "image",
        "default": "",
        "description": "Slide background image"
      },
      {
        "name": "title",
        "type": "string",
        "default": "",
        "description": "Slide headline"
      },
      {
        "name": "text_color",
        "type": "color",
        "default": "#FFFFFF",
        "description": "Slide text color"
      },
      {
        "name": "enabled",
        "type": "boolean",
        "default": true,
        "description": "Enable this slide"
      },
      {
        "name": "linked_product_ids",
        "type": "product_multi_select",
        "description": "Products linked from this slide"
      }
    ]
  }
]
```

---

## Accessing Theme Data in Liquid

The `theme_data` object is automatically injected into **every** section template. Access values using dot notation:

### Simple Values

```liquid
<h1>{{ theme_data.hero_headline }}</h1>

<p style="font-size: {{ theme_data.font_size_base }}px;">
  Welcome to our store
</p>

{% if theme_data.hero_show_overlay %}
  <div class="hero-overlay"></div>
{% endif %}
```

### Select Values

```liquid
<body class="scheme-{{ theme_data.color_scheme }}">
  ...
</body>
```

### Multi-Select Values

```liquid
{% for badge_type in theme_data.product_badge_types %}
  {% if badge_type == "sale" and product.sale_price %}
    <span class="badge badge-sale">Sale</span>
  {% endif %}
{% endfor %}
```

### Object Array Values

```liquid
{% for slide in theme_data.hero_slides %}
  {% if slide.enabled %}
    <div class="slide" style="color: {{ slide.text_color }}">
      {% if slide.image != blank %}
        <img src="{{ slide.image }}" alt="{{ slide.title }}" />
      {% endif %}
      <h2>{{ slide.title }}</h2>
    </div>
  {% endif %}
{% endfor %}
```

### Entity Multi-Select and Single-Select Values (IDs)

`product_multi_select`, `category_multi_select`, and `page_multi_select` are stored as a flat array of **string IDs**. `product_single_select`, `category_single_select`, and `page_single_select` are stored as a **single string ID** (or `""` if unset). Resolve them inside your template against entities already in scope, or print them and hydrate from `script.js`. See [Resolving IDs in Templates](#resolving-ids-in-templates) for the full pattern.

```liquid
{% comment %} Render the merchant's featured products in their chosen order {% endcomment %}
<div class="featured">
  {% for fid in theme_data.featured_product_ids %}
    {% assign featured = products | where: "id", fid | first %}
    {% if featured %}
      <a href="/products/{{ featured.slug }}">{{ featured.name }}</a>
    {% endif %}
  {% endfor %}
</div>
```

```liquid
{% comment %} Single product ID — guard blank before resolving {% endcomment %}
{% if theme_data.hero_product_id != blank %}
  {% assign hero = products | where: "id", theme_data.hero_product_id | first %}
  {% if hero %}
    <a href="/products/{{ hero.slug }}">{{ hero.name }}</a>
  {% endif %}
{% endif %}
```

---

## Per-product theme data (`product_theme_data`)

Some settings should vary **per product** (custom badge text, extra tabs, highlight flags). Define them in **`product-data-schema.json`** — the same field types as `schema.json` (primitives, select, multi-select, entity pickers, `object_array`, optional root-level `group`).

| File | Upload field | Liquid variable |
| ---- | ------------ | ---------------- |
| `product-data-schema.json` | `product_theme_schema` | `product_theme_data` on product **detail** sections; `product.product_theme_data` in product **listing** sections |

### How merchants configure values

1. You ship `product-data-schema.json` with the theme template.
2. On the **product create/edit** page in the seller dashboard, merchants see a **Theme data** accordion when the active theme defines a schema.
3. Values are saved per product and exposed in Liquid only in **product section** templates (see table above).

### Accessing in Liquid

**Product detail page** — use `product_theme_data` in section templates for that page (`product-details`, `gallery`, `product-description`, `reviews`, `fixed-buy-button`, fake widgets, etc.):

```liquid
{% if product_theme_data.custom_badge_title != blank %}
  <span class="product-badge">{{ product_theme_data.custom_badge_title }}</span>
{% endif %}

{% for tab in product_theme_data.desc %}
  <h3>{{ tab.title_headline }}</h3>
  <p>{{ tab.title_desc }}</p>
{% endfor %}
```

**Product listing sections** — use `product.product_theme_data` only in `featured-products`, `list-products`, `home-products-grid`, `products-grid`, and `related-products` when looping `products`:

```liquid
{% for product in products %}
  {% if product.product_theme_data.custom_badge_title != blank %}
    <span class="badge">{{ product.product_theme_data.custom_badge_title }}</span>
  {% endif %}
{% endfor %}
```

:::tip
`product_theme_data` / `product.product_theme_data` and `theme_data` are independent. `section_data` is not available in product sections — only in custom home section templates.
:::

Example `product-data-schema.json`:

```json
[
  {
    "name": "custom_badge_title",
    "type": "string",
    "default": "",
    "description": "Badge label on the product card"
  },
  {
    "name": "desc",
    "type": "object_array",
    "description": "Extra product tabs",
    "fields": [
      {
        "name": "title_headline",
        "type": "string",
        "default": "",
        "description": "Tab title"
      },
      {
        "name": "title_desc",
        "type": "string",
        "default": "",
        "description": "Tab body"
      }
    ]
  }
]
```

---

## Using Theme Data in CSS

You can also use `theme_data` values as inline styles to make CSS dynamic:

```liquid
<section
  class="hero"
  style="
    --primary: {{ theme_data.color_primary }};
    --font-base: {{ theme_data.font_size_base }}px;
  "
>
  <h1>{{ theme_data.hero_headline }}</h1>
</section>
```

Then reference those variables in `style.css`:

```css
.hero {
  color: var(--primary);
  font-size: var(--font-base);
}
```

:::tip
For global color values, prefer using the [Palette](./palette) system instead of `theme_data`. The palette automatically injects CSS variables on `:root`. Use `theme_data` for settings that go beyond the built-in palette colors — fonts, toggle flags, content strings, repeatable items, etc.
:::

---

## Schema Field Reference

| Property      | Required                                                                     | Type     | Description                                                                                                                                                                                                                                                  |
| ------------- | ---------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`        | Yes                                                                          | `string` | Unique key — becomes `theme_data.{name}` in Liquid                                                                                                                                                                                                           |
| `type`        | Yes                                                                          | `string` | One of: `string`, `number`, `color`, `boolean`, `checkbox`, `image`, `video`, `select`, `multi_select`, `product_multi_select`, `category_multi_select`, `page_multi_select`, `product_single_select`, `category_single_select`, `page_single_select`, `object_array` |
| `description` | Yes                                                                          | `string` | Label shown to merchants in the settings form                                                                                                                                                                                                                |
| `default`     | No (not allowed for entity multi-select or entity single-select field types) | varies   | Default value when merchant hasn't set one                                                                                                                                                                                                                   |
| `options`     | For `select` / `multi_select`                                                | `array`  | Array of `{ label, value }` objects                                                                                                                                                                                                                          |
| `fields`      | For `object_array`                                                           | `array`  | Array of nested field definitions (primitive, select, multi-select, entity multi-select, or entity single-select — no nested object arrays)                                                                                                                  |
| `group`       | No                                                                           | `string` | **Root-level fields only.** Optional label to batch consecutive fields in the settings UI; not stored and not available in Liquid ([Optional editor grouping](#optional-editor-grouping-group))                                                              |

### Stored Value by Type

| Type                     | Stored Value                                     | Example                                   |
| ------------------------ | ------------------------------------------------ | ----------------------------------------- |
| `string`                 | `string`                                         | `"Welcome"`                               |
| `number`                 | `number`                                         | `16`                                      |
| `color`                  | `string` (hex)                                   | `"#1A1A2E"`                               |
| `boolean` / `checkbox`   | `boolean`                                        | `true`                                    |
| `image`                  | `string` (URL)                                   | `"https://files.easy-orders.net/img.jpg"` |
| `video`                  | `string` (URL)                                   | `"https://files.easy-orders.net/video.mp4"` |
| `select`                 | `string` (one of `options[].value`)              | `"dark"`                                  |
| `multi_select`           | `string[]` (subset of `options`)                 | `["sale", "new"]`                         |
| `product_multi_select`   | `string[]` of product IDs (in merchant's order)  | `["prod_abc", "prod_xyz"]`                |
| `category_multi_select`  | `string[]` of category IDs (in merchant's order) | `["cat_a", "cat_b"]`                      |
| `page_multi_select`      | `string[]` of page IDs (in merchant's order)     | `["page_1", "page_2"]`                    |
| `product_single_select`  | `string` — one product ID, or `""` if unset      | `"prod_abc"`                              |
| `category_single_select` | `string` — one category ID, or `""` if unset     | `"cat_a"`                                 |
| `page_single_select`     | `string` — one page ID, or `""` if unset         | `"page_1"`                                |
| `object_array`           | `Array<Record<string, value>>`                   | `[{ "title": "…", … }, …]`                |
