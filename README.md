# Bing Chen's academic homepage

This GitHub Pages site uses [Academic Pages](https://github.com/academicpages/academicpages.github.io) as its Jekyll theme. The theme revision is pinned in `_config.yml`. The stylesheet is compiled from that revision with Dart Sass for compatibility with the GitHub Pages branch builder.

## Preview and update

Run `bundle install` and then `bundle exec jekyll serve`. Open `http://localhost:4000/` for English or `http://localhost:4000/zh/` for Chinese.

- Edit `index.html` and `zh/index.html` for the homepage content.
- Edit `_config.yml`, `_data/authors.yml`, and `_data/navigation.yml` for the profile details and navigation.
- The site publishes from the root of `main`.

If you edit the theme scripts, rebuild their browser bundle from the repository root with Node.js.

```sh
npx uglify-js@3.19.3 assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
```

## Credits

The Academic Pages theme and its original Minimal Mistakes work are distributed under the [MIT license](LICENSE-Academic-Pages.txt). Local adjustments to the masthead and author sidebar support both language editions.

The original site used [Strata by HTML5 UP](https://html5up.net/strata), licensed under [CC BY 3.0](LICENSE.txt), and sample photos from [Unsplash](https://unsplash.com/). Local DM Sans and Instrument Serif font files are distributed under the SIL Open Font License.
