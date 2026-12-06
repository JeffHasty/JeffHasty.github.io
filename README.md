# jeffhasty.github.io

The personal page served at <https://jeffhasty.github.io/>.

Two files and no build step: `index.html` holds the content, `style.css` holds
the look. Nothing is generated, nothing is installed, and there is no toolchain
that can rot. Open `index.html` in a browser to see exactly what the site will
look like.

## Editing it

Edit `index.html`, commit, push. GitHub Pages rebuilds in a minute or two.

    git add index.html
    git commit -m "..."
    git push

Each section carries an HTML comment saying what belongs there, and the
unwritten ones are marked `class="todo"`, which renders as a highlighted block.
**Delete the `todo` class along with the placeholder text** when you fill a
section in — anything still highlighted on the live page is still unwritten,
which is the point of marking them.

## What is deliberately not here

- **No contact address in the markup.** An address on a public page gets
  scraped. Decide what you want public before filling the contact section; a
  link to an institutional directory page is the usual compromise.
- **No analytics, no fonts, no CDN.** The page loads nothing from anywhere
  else, so it works offline and sets no cookies.

## The other site

`jeffhasty.github.io/parameters/` is a separate repository
(`JeffHasty/parameters`) and is unaffected by anything here. A user site and a
project site coexist: this repository owns the bare URL, that one owns its own
path.
