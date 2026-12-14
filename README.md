# Web Developer for Beginners


A personal toolbox of **ready-to-use code snippets, cheat sheets and notes** collected while working as a web developer. Everything is small, practical and easy to copy into a real project: HTML, CSS, JavaScript, jQuery, PHP, Python, WordPress, MySQL and cPanel.

If you are starting out in web development, browse the folders below, grab what you need and adapt it.

> Previously named **Perfect-Start**.

## What's inside

| Folder / file | What you'll find |
| --- | --- |
| [`perfect HTML/`](perfect%20HTML) | Pure-CSS popup, accordion built with `<details>`, and a horizontal slider example |
| [`Perfect CSS/`](Perfect%20CSS) | Base styles, a responsive container, responsive font sizes, video control styling |
| [`Perfect JS/`](Perfect%20JS) | 25+ vanilla JS and jQuery snippets (see the list below) |
| [`jquery/`](jquery) | Plain AJAX request example and jQuery cheat sheet links |
| [`perfect PHP/`](perfect%20PHP) | Country-based visitor blocking using an IP geolocation API |
| [`Perfect python/`](Perfect%20python) | Web-scraping scripts with Requests and BeautifulSoup |
| [`Google Dorking/`](Google%20Dorking) | How to link straight to a piece of text on a page |
| [`Perfect Notes/`](Perfect%20Notes) | UI/UX notes |
| [`wordpress notes.txt`](wordpress%20notes.txt) | WordPress theme notes: template files, page templates, search and post templates |
| [`Cpanel CheatSheet.txt`](Cpanel%20CheatSheet.txt) | Link to a cPanel feature cheat sheet |
| [`MySQL.txt`](MySQL.txt) | Link to a MySQL cheat sheet |
| [`error Info.txt`](error%20Info.txt) | The five classes of HTTP status codes (1xx to 5xx) |
| [`GPT Tricks.txt`](GPT%20Tricks.txt) | Prompt structure (Context, Task, Instructions, Data) and a list of handy AI tools |
| [`own-carousel-1.0.1.zip`](own-carousel-1.0.1.zip) | A small custom carousel (JS and CSS, with minified versions) |

## JavaScript snippets

Everything in [`Perfect JS/`](Perfect%20JS), grouped by purpose.

**DOM and layout**
- `element-cloner.js`: clone an element into another parent
- `class add with JS.js`: set and replace CSS classes
- `dom-element-height.js`: get the full document height
- `element height-distance-etc.js`, `element-distance-from-screen.js`: position and size of an element
- `Visibility Checker.js`: check whether an element is really visible
- `content length after dots.js`: trim text and add "..."
- `rotate-svg-element-inside-svg.js`: rotate an SVG element

**Sliders and responsive helpers**
- `slider equliser function.js`, `Slider eqaulier.js`: equalise slide heights in a carousel
- `responsive-font-size.js`: adjust font size by screen width

**Popups and forms**
- `Popup code.js`, `perfect popup-code without error .js`: close a popup when clicking outside it
- `business-email.js`, `buisness_email_checker.js`: reject free email domains (Gmail, Yahoo and so on) in a form

**Animation and effects**
- `rendom-animation.js`: apply random animations to an element
- `bluring-words.js`: rotating, blurring headline words
- `scoll animation delay.js`: ScrollReveal with a delay

**Visitor info and tracking**
- `Tracker.js`, `Journey-tracker.js`: record the pages a visitor browses in `sessionStorage` and fill a form field with them
- `GEO Info Fetcher.js`: get the visitor's country from an IP API
- `bowser-detector.js`: detect the visitor's browser

## Python scripts

Two small scrapers in [`Perfect python/`](Perfect%20python):

- `img extractor.py` prints every image `src` on a list of pages
- `h2 extractor.py` prints every `<h2>` heading on a list of pages

```bash
pip install requests beautifulsoup4 lxml
python "Perfect python/h2 extractor.py"
```

Edit the `urls` list at the top of each script first. `img.csv`, `img.txt` and `links.txt` are sample output files.

## How to use

1. Clone or download the repo:
   ```bash
   git clone https://github.com/JaspinderSinghMudhar/Web-Devloper-for-Beginner.git
   ```
2. Open the folder for the language you need.
3. Copy the snippet into your project and replace the placeholder selectors (such as `.popup` or `.over-js`) with your own.

Some snippets include their own `<script>` or `<style>` tags so they can be pasted straight into an HTML page or a WordPress editor. Remove those tags if you are saving the code in a separate `.js` or `.css` file.

## Cheat sheet links

Several folders contain a short `README.md` or `.txt` file with a link to a good external cheat sheet: HTML, CSS, JavaScript, jQuery, MySQL, cPanel and WordPress.

## Contributing

Found a bug or have a snippet worth adding? Open an issue or send a pull request.

## Authors

- **Jaspinder Singh** ([@JaspinderSinghMudhar](https://github.com/JaspinderSinghMudhar)), website: https://jaspinder-singh.com/
- **Ankita Kumari**
