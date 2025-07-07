# Welcome to the informatics-website wiki!

This site is made using the [Material for MkDocs theme](https://squidfunk.github.io/mkdocs-material/) as a base for the theme and structure, plus custom HTML, CSS, and Python scripts. This wiki serves to document how the site works and how it is updated. 

## General description

This is a description of the structure of the site directory and the contents of its sub-folders.

| Folder/file  | Description |
|--------------|-------------|
| `data/`      | This contains various .json and .csv files that contain site data for the Resources, About (home), Profile, Previous events, and Glossary pages. When the page is built, the data in these files is read and placed in the appropriate pages. |
| `docs/`      | This folder contains the Markdown pages used by MkDocs to generate the site. The structure of files and folders in this directory should directly mirror that of the navigation of the website set-up in the main `mkdocs.yml` config file. There are some extra folders (*e.g.* `assets/` and `css/`) that are not directly related to the structure of the site that will be explained later. |
| `scripts/`   | Python scripts that read data from the .json and .csv files in `data/` and generate HTML that is inserted into Markdown templates for the About, profile, and tags pages. This occurs automatically when the site is built via the `mkdocs-gen-files` and `mkdocs-macros` plugins. This folder also contains `macros.py` which holds the code run by the `mkdocs-macros` plugin. |
| `templates/` | Markdown and HTML templates for the About page and profile cards and pages. |
| `mkdocs.yml` | This is the main configuration file for MkDocs and includes parameters relating to website navigation, style, and even some content. See comments within the file. |

# Table of contents

Below are links to the sub-pages of this wiki that describe various parts of the site one may wish to edit.

1. [[Building the site locally to edit|01-Building-the-site-locally-to-edit]]
2. [[Editing pages|02-Editing-pages]]
3. [[Workshops as submodules|03-Workshops-as-submodules]]
4. [[Formatting links|04-Formatting-links]]
5. [[Creating your own profile page|05-Creating-your-own-profile-page]]
6. [[Custom styles|06-Custom-styles]]
7. [[Images and Icons|07-Images-and-icons]]
8. [[Notable configuration settings in mkdocs.yml|08-Notable-configuration-settings-in-mkdocs.yml]]
9. [[Link checker|09-link-checker]]

