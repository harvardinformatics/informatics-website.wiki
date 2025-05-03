# Images

All images on the site are located in `docs/img/`. Images include profile pictures, software logos, and background banners. But any type of image can be added to this directory and then linked to in a given Markdown page.

# Icons

Icons refer to images or decorated text that appear in-line with other text and scale with it. We use some icons that are bundled with the Material theme and some custom icons.

## Material bundled icons

### Specifying icons in the footer

For some of the icons in the footer and on the Contact page, we use icon sets that are bundled with the Material theme. See [their docs](https://squidfunk.github.io/mkdocs-material/reference/icons-emojis/) for more information, including a great search bar the brings up the image of the icon as well as the code to use it in the site.

For the footer icons, these are set in the `mkdocs.yml` configuration file under `extra: social:`. In this section you specify entries that will appear in the footer with both an icon and a link, e.g.:

```
- icon: fontawesome/brands/slack
  link: https://fas-bioinformaticspub.slack.com/
```

for the Bioinformatics public Slack.

Here, the path to the icon is relative to its location in the Material theme, which can sometimes be difficult to discern and is not well documented. Here is the file structure of the icons within the Material theme github: [Material bundled icon paths](https://github.com/squidfunk/mkdocs-material/tree/ab5ccbe6b8c49dbf58a25eb066a98b243a382967/material/templates/.icons). The path itself in the Material repo is `material/templates/.icons/`. Use the links provided in the documentation to browse icons, and then find their associated file name at that path.

Also note that the icon files all have the .svg extension, but this is not included in the path to the icon.

### Specifying icons in Markdown files

You can also use these bundled icons directly in Markdown files, as we do on the Contact page. In this case we use a different syntax:

```
:fontawesome-brands-slack:
```

This syntax is provided in the nice [icon search bar in the Material for mkdocs documentation](https://squidfunk.github.io/mkdocs-material/reference/icons-emojis/).

In this case, the icon path is bracketed by colons (`:`), and slashes (`/`) are replaced with dashes (`-`).

These icons can also have custom styles applied using the following syntax:

```
:fontawesome-brands-slack: { .contact-icon }
```

Here, `{ .contact-icon }` refers to a class in our custom CSS file `docs/stylesheets/extra.css`. We use this on the Contact page to keep the icon as a clickable link without changing its color to red.

For more information on using icons in Markdown files see [this section](https://squidfunk.github.io/mkdocs-material/reference/icons-emojis/#using-icons) of the Material docs.

## Custom icons

We also use a couple of custom icons for the FAS RC logo and the Harvard shield logo. In order to use these as icons and not images, we first must tell the site where to look for them. We do this in the `mkdocs.yml` configuration file with the following:

```
  - pymdownx.emoji:
      emoji_index: !!python/name:material.extensions.emoji.twemoji
      emoji_generator: !!python/name:material.extensions.emoji.to_svg
      options:
        custom_icons:
          - docs/assets/.icons
```

Note that `docs/assets/` is the same folder where we put our template for the banner section on the About (home) page (`docs/assets/home.html`).

Now, any .svg images we place in that folder can be used as icons as described above. For example, in the footer:

```
    - icon: custom/fas-rc-logo
      link: https://www.rc.fas.harvard.edu/
```

or inline on a Markdown file, as in the Contact page:

```
:custom-fas-rc-logo:
```

See [this section of the Material docs](https://squidfunk.github.io/mkdocs-material/setup/changing-the-logo-and-icons/#customization) for more information on using custom icons.

## "Icons" in the profile cards

Though the links to an individual's Google Scholar or github page in their profile card on the About page look like icons, they are actually images (see `docs/img/icons/`). This is because of all the extra custom styles applied to them.