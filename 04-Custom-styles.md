For the custom HTML portions of the site, like the About page banner, profile cards, Resources page, tag tables, and Software page, we use corresponding custom CSS located in the `docs/stylesheets/extra.css` file. 

A few important styles are described below.

# 1. The primary color scheme

The main black color (actually `#262626`) is set by first setting `primary: custom` under the `palette:` section in the configuration file `mkdocs.yml`. Then, in `docs/stylesheets/extra.css`, we set the main palette with:

```
:root {
  --md-primary-fg-color:        #262626;
  --md-primary-fg-color--light: #ec8f9c;
  --md-primary-fg-color--dark:  #6d1220;
}
```

Likewise, the light color for links throughout the site is set with:

```
.md-typeset a {
  color: #EF5552 !important;
}
```

And the link color in the footer is set with:

```
.md-footer-meta.md-typeset a {
  color: #ffffff !important;
}
```

Most other colors follow the default Material theme.

# 2. The CSS grid

For custom CSS layouts, a grid system is used to space out elements in rows throughout the site. This is specified under the _/* Grid */_ heading in `docs/stylesheets/extra.css`.

Briefly, the grid has a class, `row`, which fills 100% the width of its parent element. Within each `row` one can then place one or more `col-N-24` elements, where **N** is any integer between 0 and 24. As long as the **N**'s of each element within a `row` add up to 24, then the content should fit nicely within the width of the `row`'s parent.

For example:

```

<div class="row">
    <div class="col-2-24"></div>
    <div class="col-8-24"></div>
    <div class="col-4-24"></div>
    <div class="col-8-24"></div>
    <div class="col-2-24"></div>
</div>

```

This grid is used as the basis for all custom HTML layouts throughout the site.

# 3. Page Navigation and Table of Contents columns

By default, the Material theme brackets page content with a Navigation column on the left and a Table of Contents column on the right.

Navigation shows the directory structure as links from the current page, while the Table of Contents shows links for each header in the page.

Throughout the site, we have disabled the Navigation column and shifted the Table of Contents to the left side of the content. This is done within the Markdown file of each page (or its template) as follows:

1. To disable the Navigation column, add this as a _header_ in the Markdown file:

```
---
hide:
    - navigation
---
```

2. To move the Table of Contents to the left, add this CSS snippet just below the _header_ in the Markdown file:

```
<style>
    .md-sidebar--secondary {
        order: 0;
    }
</style>
```

# 4. Banner background image on main page (`docs/index.md`)

Recall that the main page `docs/index.md` is generated via a Markdown template, HTML template, and Python script. To change the background image in the banner, one needs to edit the HTML template for the banner: `docs/assets/home.html`.

In that file, find the embedded CSS styles for the class `.banner-row-container` and edit that path to the `background-image`:

```
.banner-row-container {
    .
    .
    .
    background-image: url(img/banners/IMG_7404.jpg);
    .
    .
    .
}
```

# 5. Responsive styles for smaller screens (mobile)

The Material for mkdocs theme is already responsive and changes styles and content depending on the size of the viewport.

For our custom styles, you will notice that many classes have two entries in `docs/stylesheets/extra.css`, usually with one being under a `@media` tag. For example:

```
.software-logo-cont {
  display: flex;
  justify-content: center;
  align-items: center;
}

@media (max-width: 1025px) {
  .software-logo-cont {
    min-height: 10vh;
  }
}
```

This means that for viewports with a width greater than 1025px, which is most desktop and laptop screens today, the first set of styles are applied. However, once the viewport width is less than 1025px, a new set of styles are applied. These styles may overwrite styles for the larger screen, or simply apply new rules to the element.

In the case of the example above, elements of class `.software-logo-cont` will keep their `display:`, `justify-content:`, and `align-items:` rules when the viewport is below 1025px, however a new rule will be applied in addition to those rules that says the minimum height of the element should be 10% of the vertical height of the viewport (`min-height: 10vh;`).