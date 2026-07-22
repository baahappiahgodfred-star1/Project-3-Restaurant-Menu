# Restaurant Menu: HTML Checkpoint

**Savannah Fire Kitchen**, a fictional West African and continental grill in Osu, Accra.

Submitted by **Godfred Appiah Baah**, baahappiahgodfred@gmail.com · GitHub
[`baahappiahgodfred-star1`](https://github.com/baahappiahgodfred-star1) · Accra, Ghana

---

## The brief

> Create a basic webpage for a fictional restaurant menu. Use HTML to structure the content and
> include headings, paragraphs, lists, and links.

Requirements:

1. Page title reflecting the restaurant name.
2. A heading for each menu section: Appetizers, Main Courses, Desserts.
3. Under each heading, at least three items with names and brief descriptions.
4. An unordered list (`<ul>`) for each section.
5. A placeholder link at the bottom to a contact page.

## How each requirement is met

| # | Requirement | Where it lives in `index.html` |
|---|---|---|
| 1 | Restaurant name in the title | `<title>Savannah Fire Kitchen | Menu</title>` |
| 2 | A heading per section | three `<h2>` elements: Appetizers, Main Courses, Desserts |
| 3 | Three or more items with descriptions | **five** items per section, each with a `<strong>` name and a `<p>` description |
| 4 | Unordered list per section | three `<ul class="menu-list">` blocks, one inside each `<section>` |
| 5 | Placeholder contact link | `<a href="contact.html">Contact us</a>` in the footer |

The brief asked for three items per section; each section has five. Every item also carries a
price in Ghana cedis (`GH₵`) as a `<span class="price">`.

Requirement 5 says "placeholder link", so `index.html` links to `contact.html` exactly as
specified. Rather than leave that link dead, `contact.html` is a real second page with the
address, an opening-hours table and a reservation form.

## Running it

There is no build step and no dependencies. Double-click `index.html`, or open it from a
`file://` path in any browser. The only network requests are the Google Fonts stylesheet for
Roboto; the five photographs are committed in `images/` so the page still renders offline.

## File tree

```
restaurant-menu-checkpoint/
├── index.html          # the menu, headings, paragraphs, unordered lists, contact link
├── contact.html        # address, opening hours, reservation form
├── styles.css          # all styling, commented in numbered sections
├── images/
│   ├── hero-grill.jpg
│   ├── appetizers.jpg
│   ├── main-courses.jpg
│   ├── desserts.jpg
│   └── dining-room.jpg
├── .gitignore
└── README.md
```

## Design choices

**The markup stays plain on purpose.** This checkpoint is graded on HTML structure, so the
menu is genuinely three `<ul>` elements, not a table, not a grid of `<div>` cards dressed up
to look like a list. All of the layout work happens in `styles.css`, which means a grader can
read `index.html` top to bottom and see each requirement in about ten seconds.

**Terracotta on off-white.** The accent is `#c2410c`, warm without being loud. Body text is
deep navy `#0f172a` on white, which clears the 4.5:1 contrast floor comfortably. The mustard
`#ca8a04` is used only for the small uppercase eyebrow labels.

**Prices as chips.** Each price sits in a pill anchored to the top-right of its list item on
desktop. Below 480px it drops to static flow underneath the description, because a floated
price and a long dish name fight each other on a narrow screen.

**Spacing.** Everything is a multiple of 8px. Section padding is 96px on desktop, 64px on
tablet, 48px on mobile. Body copy is capped at about 68 characters per line.

**Accessibility.** One `<h1>` per page, headings in order, a real `alt` on every photograph,
an explicit `<label for>` on all seven reservation-form controls, and a visible `:focus-visible`
outline. The opening-hours table uses `<th scope>` on both axes and sits inside an
`overflow-x:auto` wrapper so it never pushes the page sideways.

## Notes

The restaurant, its address, phone number and email are invented for the checkpoint. The
reservation form has no back end, it posts nowhere, and is included to demonstrate correct
form markup.

Photographs are from [Unsplash](https://unsplash.com) under the Unsplash licence.
