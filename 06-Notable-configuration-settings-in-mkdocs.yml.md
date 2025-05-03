## Settings table

| Setting                                      | Description                                                                                       |
|----------------------------------------------|---------------------------------------------------------------------------------------------------|
| `site_name: Harvard FAS Informatics Group`   | Sets the name that appears in the upper left of all pages.                                        |
| `copyright: © 2023-2025 \| Harvard FAS Informatics`| Sets the copyright text to appear in the footer.                                            |
| `- navigation.tabs.sticky` under `theme: features:` | Ensures that the navigation banner links stay at the top of the page while scrolling.      |
| `favicon: img/Icon_bw.png` under `theme:`    | Sets the image that appears next to the site name in a browser's tab.                             |
| `logo: img/fas-shield-logo.png` under `theme:` | Sets the image that appears next to the site name in the upper left of each page.               |
| Under `hooks:`                               | All the custom scripts that will be run when the page is built.                                   |
| Under `extra: social:`                       | The links and associated icons that will appear in the footer of each page.                       |
| `home_cover_image: img/Icon_bw.png`          | The logo that will appear in the banner on the main page (currently DISABLED in `docs/assets/home.html`). |
| `home_tagline: FAS Informatics`              | The main title text that will appear in the banner on the main page.                              |
| `home_description: Bioinformatics training, collaboration, and research` | The sub-title text that will appear in the banner on the main page.                              |
| `home_button` settings                       | Controls the text and links of the buttons in the banner on the main page.                        |


## Disabling jupyter notebook rendering

When modifying the site locally, it can take a while to rebuild the site, which is annoying if you are making many changes. The time to rebuild can be drastically reduced by not re-rendering the jupyter notebooks for the workshops each time. To disable this, simply uncomment this line in `mkdocs.yml`:

```{yaml}
# ignore: ['*.ipynb']
```

However, be sure to re-comment before pushing. To facilitate this, we have added a [pre-commit hook](https://github.com/harvardinformatics/informatics-website/blob/main/.githooks/pre-commit) (a script that runs as you commit your changes) that automatically looks at this line and re-comments it if it has been uncommented. In order to enable this pre-commit hook, you must configure github to look for scripts in this folder. While in the root folder of the project, run:

```{bash}
git config core.hooksPath .githooks
```

Then, during each commit, you should see the message `Running pre-commit hook via sh...`.


