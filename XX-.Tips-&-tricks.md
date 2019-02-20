### Performance

1. Deploy your site to a web server that supports HTTP2:

- this will load the CSS and JS scripts quicker. 

2. When adding JS dependencies to a page or post:

- *don't add jQuery* - use a smaller, faster alternative. 
- you can use `cash-dom` (recommended), `cheerio` or `sprint-js`, or `chibi-js` instead.

3. Don't use too many JS deps:

- only use what you need - the JS dependencies are *optional*.
- your blog will still work with no JavaScript dependencies.

4. Use system fonts only:

- to disable Google Fonts, set `$blog_fonts=""` in the `.site_config` config file
- your pages will load quicker, but you lose control over how your fonts look
- most systems have decent looking system fonts with good Unicode support these days