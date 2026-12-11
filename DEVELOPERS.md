# :construction: "SAMO" Goodreads Utility - Developers

User documentation: [README](README.md)

## Source files and versions

The source is the single file `src/js/goodreads.utility.js`: the version history is kept on git, and the current version is the `_VERSION` constant inside the file (to be updated together with `package.json` and the title of the README).
The files of the previous versions (until 2.6.5, one file per version) are kept in `src/js/OLD_previous_history_with_git`.

## Build

The editable citation data is stored in `src/js/CITAZIONI.json`. To keep the JSON separate from the source while distributing one JavaScript file, install the development dependency ([terser](https://terser.org/), used for minification) and run:

```sh
npm install
npm run build
```

The build embeds `CITAZIONI.json` into `src/js/goodreads.utility.js` and minifies the result to `dist/goodreads.utility.min.js`. Newlines in citation strings are preserved and rendered with `white-space: pre-line`.

The bookmarklet loads `dist/goodreads.utility.min.js` from GitHub Pages: after a push on `master`, all users receive the new version.

## Bookmarklet configuration

Options of the `samoGoodreadsUtility` object (defined in the bookmarklet, before loading the script) are documented in the comment at the beginning of `src/js/goodreads.utility.js`; an example is `src/js/bookmarklet/config.samo.js`.

## Next steps

* documentation
   * create a "how it works" documentation
   * italian documentation version too
   * demo video: reduce size and upload on github (max 25mb limit)
* code improvements
   * internationalization of messages and labels
   * create a Chrome extension
   * write ES6 code
