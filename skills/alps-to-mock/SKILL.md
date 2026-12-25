---
name: alps-to-mock
description: Generate website mock (HTML pages + JSON API responses) from ALPS profile. Converts ALPS semantic descriptors to static HTML pages and HAL-format JSON API mock files. Use when user says "ALPS to mock", "alps2mock", "generate mock", "create mock site", "generate HTML from ALPS", "ALPSからモック", "モックを生成", "HTMLモックを作成", or asks to create a website prototype from ALPS.
---

# ALPS to Website Mock Generator

Generate static HTML pages and JSON API mock responses from an ALPS profile.

## Before You Start

You need the path or URL of the profile. If the user did not say otherwise, start from the wireframe (level 2), write to `mock/`, and skip the i18n file. Say which level you made and what comes next.

| Level | What it is |
|-------|------------|
| 1. Bare HTML | Readable, no design |
| 2. Wireframe | What is on the page and in which order, in real words, with ALPS ids. No layout, no color |
| 3. Production quality | A finished design |

## Workflow

### Read the Profile

- **Semantic descriptors** — Fields with data (no `type` or `type="semantic"`)
- **States** — Descriptors a transition goes to (`rt`), or that contain others and are used by no other descriptor (Taxonomy). A group used inside a state, such as an address or a list row with its links, is not a state
- **Transitions** — Descriptors with `type` (safe/unsafe/idempotent) and `rt` (Choreography)

### Generate the Files

Write the HTML pages, `level1.css`, `level2.css`, and the JSON API files. Write `level3.css` only after the user approves the wireframe, or when they asked for level 3 at the start.

**ALPS profile link:**
- Keep a JSON copy at `profile/alps.json` in every case: download a URL, convert XML. The commands below read this copy
- If the ALPS profile is specified as a URL: use `<link rel="profile" href="{URL}">` as-is
- If the ALPS profile is specified as a file path: use `<link rel="profile" href="../profile/alps.json">`

Copy `level2.css`, `mock-switch`, and `mock-check` from the skill directory; do not rewrite them. Then add the ids of the form fields to `level2.css` from the profile:

```bash
skill=/path/to/skills/alps-to-mock
mkdir -p {output-dir}/css {output-dir}/profile   # put the JSON copy of the profile in profile/ first
cp $skill/mock-switch $skill/mock-check {output-dir}/
cp $skill/level2.css {output-dir}/css/
jq -r '[.. | objects | (select((.type // "semantic") == "semantic") | .id // empty), (.href // empty | select(test("^[^#]+#")) | sub("^[^#]+#"; ""))] | unique[]
  | "label:has(> [class=\"\(.)\"])::after { content: \"\(.)\"; }"' {output-dir}/profile/alps.json >> {output-dir}/css/level2.css
```

Run it again when the profile changes.

### Check the Result

The mock is finished when the last line of `mock-check` starts with `OK`, every link between the pages resolves, and the JSON parses. `mock-check` does not look at the last two. Report the count.

```bash
{output-dir}/mock-check {output-dir}/profile/alps.json {output-dir}/html/*.html
```

`mock-check` opens every page in Chrome at a desktop and a phone width and compares each state with the profile. A page with one item missing looks complete, so a screenshot does not replace the count.

```text
state                   ALPS    shown    field   hidden  missing
LoanIndex                 15       14        0        1        0
Loan                      18       13        0        5        0
total                     33       27        0        6        0

hidden: loanId
not the same on every page of a state:
  html/loan.html has no returnedOn doUndoReturn
  html/loan-returned.html has no doReturnLoan
OK, if the lists above are intended
```

`ALPS` counts the descriptors of the state and the fields of its unsafe and idempotent transitions. Read the lists; the tool cannot tell an intention from a mistake, and a forgotten element in a list still ends in `OK`. Report each listed item with its reason. An item without a reason is missing, so add it:

| List | Ask |
|------|-----|
| `hidden` | Are these only identifiers, or parts that a button opens? |
| `only in a form field` | Is there really no place that shows the value? |
| `not the same on every page of a state` | Is each difference right for that case (an empty list, a returned loan, a menu closed on a phone)? |
| `not in the form` | Does the form send this identifier another way, such as in its path? |

| Failure | Fix |
|---------|-----|
| `MISSING` | No page has the element, or it is always empty in the finished look. Add it, or remove the descriptor from the state in ALPS; ask the user which is right. For an identifier that the form sends in its path, give the descriptor `def="https://schema.org/identifier"` |
| `NOT SHOWN` | The CSS hides the element on every page, or the element breaks a rule in "HTML Rules". If a button opens it, put `aria-controls` with the id of the opened part on the button |
| `NO PAGE` | Make a page for the state |
| `NO STATE` | Put the id of the state on the container of the page. Do not pass pages that have no state, such as an error page |
| `NO CSS` | A stylesheet does not load, so nothing it hides can be seen |
| `TOO WIDE` | The page scrolls sideways at that width |
| `MENU` | The menu copies the title of the transition. Use the title of the state it goes to |

## Pages

- Each state is a page, `html/{state id in lowercase}.html`. `html/index.html` is a copy of the state where a user starts; infer it if the profile does not say
- When a state looks different in some case, such as an empty list or a returned loan, add a page for the case: `loan-returned.html`. Do this with the full sample data, not in the wireframe
- **Every element that shows an ALPS item has the id of the item as its `class`**: the container has the state, the element with the value has the field, and the `<a>` or `<form>` has the transition. A row in a list has the id of its group: `<li class="LoanRow">`. `mock-check` and the CSS both depend on it
- **Use no other classes.** The same HTML then works with all three CSS files, and `mock-switch` only has to change the `<link>`
- A `safe` transition is a link, or a search form if it has fields that the user fills in. An `unsafe` or `idempotent` transition is a form with its fields
- Every form uses `method="get"` and goes to the page of `rt`, so that the mock works as static files
- Forms go in `<main>` next to the content they act on. Links between pages go in the `<nav>` at the end, like `_links` in HAL. The link in a list row stays in its row
- Choose elements and input types from `def`. An identifier is an `<input type="hidden">` in a form, and `<span class="loanId" hidden>` elsewhere
- When the look depends on a value, put the value in the element, `<data class="available" value="false">On loan</data>`, and select it with `.available[value="false"]`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book - ALPS Book Store</title>
  <link rel="profile" href="../profile/alps.json">
  <link rel="stylesheet" href="../css/level2.css">
</head>
<body>
  <header>
    <h1>Book</h1>
  </header>
  <main>
    <article class="Book">
      <h2 class="title">The Art of Programming</h2>
      <dl>
        <dt>Author</dt>
        <dd class="author">Jane Smith</dd>
        <dt>Price</dt>
        <dd class="price">¥2,480</dd>
      </dl>
      <form method="get" action="shoppingcart.html" class="doAddToCart">
        <input type="hidden" name="id" value="BK-001" class="id">
        <label>Quantity <input type="number" name="quantity" min="1" value="1" class="quantity"></label>
        <button type="submit">Add to cart</button>
      </form>
    </article>
  </main>
  <nav>
    <h2>Links</h2>
    <ul>
      <li><a href="catalog.html" class="goToCatalog" title="All books on sale">Book Catalog</a></li>
    </ul>
  </nav>
  <footer>
    <p>Mock generated from ALPS profile: ALPS Book Store</p>
  </footer>
</body>
</html>
```

### HTML Rules

- **Put the most important thing first.** ALPS says what a page has, not what matters most, so the order is a design decision of its own: what the user came to see or do goes on top, rare and destructive actions at the end. It is the reading order on a phone and for a screen reader too. Tell the user the order you chose
- **Write real words, never placeholder text.** Headings, labels, buttons, the message of an empty list, and one realistic value for each item: `<span class="itemName">Takoyaki pan</span>`, not "Item name" or lorem ipsum. Two rows are enough to show a list. An element you cannot fill stays empty and is drawn as a gray bar: its content is not decided yet, so ask the user
- **Put each field inside its label** — `<label>Item <input type="text" name="itemName" class="itemName"></label>`
- **Put the class of a picture on its parent** — `<span class="photo"><img alt=""></span>`
- **Use `hidden` only for identifiers**
- **Do not draw anything that ALPS does not have.** If a page seems to need a photo or a search box, ask the user and change ALPS first

### Words on the Page

The `title` of a transition explains the operation to a reader of the profile ("See the weekly lessons"). A person on the page already knows where they are, so write the words for the place:

| Place | Words | Example |
|-------|-------|---------|
| Menu | The `title` of the **state** the link goes to (`rt`) | `goTeacherWeek` → "Weekly lessons", not "See the weekly lessons" |
| Link in the content | What the user does or gets next | `goLessonNote` → "Write the notebook", not "Open the page to write the notebook" |
| Button | A short verb, without what the heading already says | "Log in" under "Guardian", not "Log in as a guardian" |

If the title of a state does not work as a menu label, fix the title in ALPS.

## CSS

### Level 1: Bare HTML (`level1.css`)

Only what makes plain HTML readable: a line length, spacing, and borders for tables. No design.

### Level 2: Wireframe (`level2.css`)

**Write what is on the page, and in which order, in real words. Do not decide the layout.**

This is information design, before visual design begins. Designers call this kind of page a [priority guide](https://alistapart.com/article/priority-guides-a-content-first-alternative-to-wireframes/). The CSS is the same for every project.

- One column and one text size. The order is the only emphasis
- Every element shows its ALPS id, form fields and repeated rows included
- Links, buttons and forms are outlined. Pictures are X-boxes. A gray bar is content that nobody has decided yet

Ask the user about it: is everything here, in order of importance, in the words you use? Layout, sizes and colors wait for level 3 with sample data. Showing them earlier draws the talk to the looks, and a designer who receives a layout can only color it in.

### Level 3: Production Quality (`level3.css`)

A design made for this application. Take the taste from its domain and its users, not from a template: a bookshop and a hospital should not look alike.

Select by ALPS class (`.Book .price`, `.doAddToCart button`), and keep colors, fonts, and spacing in custom properties. It must work by opening the file, on a phone and on a desktop, so use no CDN and no build step. Google Fonts is the only exception.

### Pages with Their Own CSS

When the project has a designer, a design system, or a CSS framework, do not write `level3.css`. The project keeps its classes and markup, and adds one thing: the ALPS id next to its own classes on the element that shows the item, and the id of the state on the container of the page.

```html
<main class="LoanIndex container mx-auto">
  <h2 class="itemName text-lg font-bold">Takoyaki pan</h2>
```

The ids are enough to count the finished app, whatever the CSS is. Save each page (one file per case, as in the mock) with a `<base>`, so that its CSS loads:

```bash
body=$(curl -fsS "$url") && printf '<!DOCTYPE html><base href="%s">%s' "$url" "$body" > built/loan.html
{output-dir}/mock-check {output-dir}/profile/alps.json built/*.html
```

## Sample Data

The wireframe has one value for each item. After it is approved, and before writing `level3.css`, grow the same HTML into the full sample data: a full page of rows, long names, an empty list. When the user chose level 1 or 3 at the start, do it right away.

The JSON API files have the full data from the start, and the wireframe shows the first records of it. A book in the catalog is the same book on its own page.

## JSON API

Write one HAL file for each state, `api/{state id in lowercase}.json`. Keys are ALPS ids, for the fields and in `_links`. A list goes in `_embedded` under the id of its group. In `_links`, `title` follows "Words on the Page": the title of the state for a `safe` transition, and the title of the transition for the others.

```json
{
  "_embedded": {
    "Book": [
      {"id": "BK-001", "title": "The Art of Programming", "price": 2480}
    ]
  },
  "_links": {
    "self": {"href": "/api/catalog"},
    "goToBookDetails": {"href": "/api/book/{id}", "title": "Book", "templated": true}
  }
}
```

Do not put `method` in a link. The HTTP method belongs to OpenAPI, not to HAL (RFC 8288).

## Labels in Another Language

If the user wants the labels in a language other than that of the profile, write `i18n/labels.json`, a map from ALPS id to label, and use it instead of `title` in the pages and in `_links`.

## Output

```text
mock/
├── mock-switch       ./mock-switch <1|2|3> changes the level
├── mock-check        ./mock-check <alps.json> <page.html>... counts what the pages show
├── profile/alps.json
├── html/             index.html and one page for each state
├── css/              level1.css, level2.css, and level3.css after approval
├── api/              one HAL file for each state
└── i18n/labels.json  optional
```
