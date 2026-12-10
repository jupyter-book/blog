---
title: "New release: myst-theme 2.2 with an experimental extension system"
date: 2026-12-10
license: CC-BY-4.0
authors:
  - id: jb-team
---

We've just released [**myst-theme 2.2.0**](https://github.com/jupyter-book/myst-theme/releases/tag/myst-to-react%402.2.0)![^mystmd]
This introduces _experimental_ support for third-party extensions to add new kinds of AST renderers, and to change how existing AST nodes (like figures) are displayed in the browser.

:::{important} You'll need mystmd `1.11.0` or newer
The new theme only works with **mystmd 1.11.0+** (or **Jupyter Book 2.1.7+**).
If you build with an older version, the build will show you an error.
You can either upgrade (see [](#upgrade-notes)), or pin to the old theme in your `myst.yml`:

```yaml
site:
  template: https://github.com/jupyter-book/myst-theme/releases/download/myst-to-react%401.4.1/book-theme.zip
```

:::

## For authors

% TODO

## For developers building on MyST

:::{caution} Extensions are experimental

We mean it! The Jupyter Book team _may_ remove support for these extensions in the future, if we identify a better path forward for bring user customisation to the theme.
:::

- **The book theme supports node-renderer extensions**.
  The 2.2 theme introduces a new _experimental_ extension system built on top of [Module Federation 2.0](https://module-federation.io/blog/v2-stable-version.html) ([#1036](https://github.com/jupyter-book/myst-theme/pull/1036), [#1032](https://github.com/jupyter-book/myst-theme/pull/1032), [#1031](https://github.com/jupyter-book/myst-theme/pull/1031), [#1018](https://github.com/jupyter-book/myst-theme/pull/1018), [#987](https://github.com/jupyter-book/myst-theme/pull/987)). This is the same technology that JupyterLab uses to load its own extensions.
  ```{figure} ./images/fancy-note-extension.png
  Custom node types (like this `fancyNote`) node can now be rendered by special theme extensions. We do not recommend introducing new node types unless strongly required.
  ```
  An example extension can be found in the MyST Theme documentation sources. Check out [the published documentation](https://myst-theme.netlify.app/extensions/) for more details.

## Changelogs

You can also read about this release at [jupyterbook.org/releases](https://jupyterbook.org/releases).
For more details, see the [myst-theme release notes](https://github.com/jupyter-book/myst-theme/releases/tag/myst-to-react%402.2.0).

(upgrade-notes)=

## Upgrade notes

Upgrade `mystmd` or `jupyter-book` first, then delete `_build` so the new theme is downloaded on your next build.

::::{tab-set}
:::{tab-item} mystmd (npm)

```bash
npm install -g mystmd
```

:::
:::{tab-item} mystmd (pip)

```bash
pip install -U mystmd
```

:::
:::{tab-item} Jupyter Book

```bash
pip install -U jupyter-book
```

:::
:::{tab-item} myst-theme
Remove the build folder and it'll automatically download the latest theme the next time you build your site:

```bash
rm -rf _build
```

:::
::::

## Try it out!

This is a big change under the hood, so we'd love your feedback!
Try the new release and [open an issue](https://github.com/jupyter-book/myst-theme/issues) if something breaks.

## Thank you contributors!

This release would not have been possible without the help of our community!
Thanks to everyone who contributed discussions, ideas, code, and review across this release:

%TODO
