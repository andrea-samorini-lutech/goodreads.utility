# :books: "SAMO" Goodreads Utility (version 3.0.0)
Bookmarklet that add some utilities to Goodreads site https://www.goodreads.com/

## Table of contents
- [Installation](#installation)
- [Utilities list](#utilities)
- [Soon next features](#utilitiesnext)
- [Versions history](#versions)
- [Known limitations and bugs](#bugs)
- [Developers area](#devarea)
***


# <a name="installation">:wrench: Installation</a>
[show Installation video (on iPad)](https://drive.google.com/file/d/1gnZtnvcJKyLXSIRJGKNTpa0OE24PblL0/view?usp=drivesdk)
1) Add a :bookmark: Bookmark "Goodreads Utility" to your browser
   - copy and paste this javascript code into the bookmark URL
      - by default this installation language is *Italian*
         > samoGoodreadsUtility={'lang':'ita'}
         
      - you can change language by replacing the 'lang' value **ita** with one of this [languages](https://andrea-samorini-lutech.github.io/goodreads.utility/docs/languages.txt)
      
      ```
      javascript:var samoGoodreadsUtility={'lang':'ita'};(function(){var s=document.createElement('SCRIPT');s.type='text/javascript';s.src='https://andrea-samorini-lutech.github.io/goodreads.utility/dist/goodreads.utility.min.js';document.getElementsByTagName('head')[0].appendChild(s);})();
      ```
2) and now, when you are visiting www.goodreads.com/ site
   - if you click the bookmark "Goodreads utility" a new menu will be shown
      ![new menu](docs/images/menu.01.added.png)
   - click on it to see utilities
      ![new menu opened](docs/images/menu.02.opened.png)
      
> Notes:
>   - :bulb: if you are synchronizing web browser bookmarks between your devices (example: pc and mobile phone and tablet), you need to install only on one browser
>   - :bulb: after you have installed on your browser, you always use the last version, and receive automatically updates (so to become aware of new features, connected to this site)
>   - :bulb: how I can be updated of new features? From the new menù, near the title "GOODREADS UTILITY" the current version is showed, you can click it to open this documentation page, and check [Versions history](#versions)

***


# <a name="utilities">:heavy_check_mark: Utilities List</a>
* **Books list: replace books to the corresponding edition of specific language**
   * Author page - [show demo video](https://drive.google.com/file/d/1OE1VPf0f9bv7j20IkdMKcF5ikPiqgA6_/view?usp=drivesdk)
      * author's books list
   * Books by author page - [show demo video](https://drive.google.com/file/d/1awKCIWlevGUQMN_Gvn-X5pJI_fwSYVCc/view?usp=drivesdk)
      * author's books list
   * Listopia pages (Listopia and Listopia voted by user...) - [show demo video](https://drive.google.com/file/d/1VCfcHIvp7rC0j2gx5gE_QRhcOSFZaI1d/view?usp=drivesdk)
      * books of this list
   * Recommendations pages (Recommendations,Recommendations by shelf,Recommendations by genre) - [show demo video](https://drive.google.com/file/d/1iIGkAofKiWssNIdafxaW5omDrUo9GPL0/view?usp=drivesdk)
      * recommended books
   * Choice Awards - [show demo video](https://drive.google.com/file/d/1FdMLCz2oJ4K5uusp64T8FzkSJLXKMhxV/view?usp=drivesdk)
      * "Nominees on your shelves" books list
   * Choice Awards Category - [show demo video](https://drive.google.com/file/d/1T36XdVEy3KcAbVQ8HVTDD7_IORhzdqT-/view?usp=drivesdk)
      * "Winner" book
      * "All nominees" books list
   * Book page - [show demo video](https://drive.google.com/file/d/195L3h-2IUKZvvmSYr9Rgv0NvJjuIEzmf/view?usp=drivesdk)
      * "Books by *author*" books list
      * "Readers also enjoyed" books list
   * Genres pages (Genres, specific genre; ex: https://www.goodreads.com/genres/art)
   * Shelf page (ex: https://www.goodreads.com/shelf/show/art-books-monographs)
   * a red icon marks the replaced books (it is reset if you start a new replacement, ex: with another language)
* **Book page: search for editions of specific language**
   [show demo video](https://drive.google.com/file/d/1eUy29y-AGs1crugvBVDqOJhs5oI4orGh/view?usp=drivesdk)
   * when you are on a BOOK page, you can find list of specific language editions
         ![Search for Italian editions](docs/images/menu.bookPage.01.searchItalianEditions.png)
   * editions can be sorted by year (newest\oldest) and publisher, or kept in goodreads order, and filtered by format
* **My Books page: bookshelves viewer**
   * when you are on MY BOOKS page, you can navigate, search and filter those shelves (by years\stars\num.pages\shelves\authors; after first data calculation, all filter you apply are on your browser)
      * Read: useful for statistics [show demo video](https://drive.google.com/file/d/19_iBt2VVuVb1bSngm6yp9PFu-iUKEoca/view?usp=drivesdk)
      * Want to Read: useful to choose the next book to read [show demo video](https://drive.google.com/file/d/1FlhaRMgYX2ZnGt2fU9CUuzwCPQD74Xj3/view?usp=drivesdk)
      * checkbox *"num pages" not available -> search on other editions*: for audiobooks (edition format *Audible Audio\Audiobook\Audio CD\Audio Cassette\MP3 CD*, where goodreads stores hours instead of pages) and books without num.pages, the num.pages are taken from the most popular Italian edition (*Paperback\Hardcover* preferred, otherwise another non-audio edition); if no edition is found, audiobook pages are estimated as hours x 25
         * the requests to goodreads are limited (default 100 per minute) to avoid the goodreads bot protection; if goodreads blocks the requests anyway, the search is paused and automatically resumed
         * the limit can be changed in the bookmarklet configuration, ex: `samoGoodreadsUtility={'lang':'ita','shelvesViewer':{'maxRequestsPerMinute':200}}`
      * shelves are shown as a tree: shelves with the same prefix (letters before the first "_" or "-", ex: *g_art*, *g_biography*) are grouped in a collapsible group, with the number of distinct books; groups with different prefixes starting with the same letter have sub-groups (ex: *w* -> *waf-algeria*, *we-francia*)
         * group names can be customized in the bookmarklet configuration, ex: `samoGoodreadsUtility={'lang':'ita','shelvesViewer':{'shelvesTreeLabels':{'g':'GENRE','w':'WORLD','waf':'Africa'}}}`
         * the tree view can be disabled with `'shelvesTree':false`
      * books list: click on a column header to sort books (click again to reverse the order)
      * books list: move the mouse over a cover to see a bigger image and the book info
* **Menu**
   * near the title, the version number opens the [Versions history](#versions), and the **?** button opens this documentation
***


# <a name="utilitiesnext">:soon: Next features</a>
* book page-search language editions
   * language
      * possibility to include editions without language defined (checkbox, default included, they must be evidenced in some way)
* Books list: replace books to the corresponding edition of specific language
   * also on those list
      * Giveaways
      * New Releases
      * other user bookshelves
      * Books similar to ... page (link "Readers also enjoyed" of book page)
   * replacing info
      * book description not already replaced
      * tooltip info replacement also in Choice awards
      * image has poor quality on "Choice awards" and "Recommendations" with View mode=cover
* reviews
   * filter to show only italian ones
* citations (inside "SAMO Goodreads utility" menù)
   * from public site's citations
      * in language (defined in "SAMO Goodreads utility" installation language)
***



# <a name="versions">:date: Versions history</a>

| Date | Version | Improvement
| :---: | :---: | :---
| 2018.12.09  | 1.0 | Search for book editions on specific language (*Italian*)
| 2018.12.30  | 1.1 | Language selection
| 2019.01.01  | 1.2 | Replace books on list to specific language (on page *Authors,Authors book,Choice Awards,Choice Awards Category*)
| 2019.01.04  | 1.3 | Replace books on list to specific language (on page *Listopia,Listopia votes of ...*)
| | | Showed current version near the title
| 2019.01.05  | 1.4 | Replace books on list to specific language (on page *Recommendations,Recommendations based by shelf,Recommendations based by genre*)
| | | Replace books on list to specific language (added red icon over images of replaced books)
| 2019.01.13  | 1.5 | Replace books on list to specific language (on page *Book*)
| 2019.01.20  | 1.6 | Replace books on list to specific language (added total searched info on counter; added checkbox "Hide books not found")
| 2019.01.20  | 1.7 | Bookshelves viewer
| 2019.01.23  | 1.8 | Bookshelves viewer (increased speed, added sequence number on books list, added tooltip on mouseover of shelves that show number of read books per years, added possibility to exclude shelves)
| 2019.01.24  | 1.9 | Search for book editions on specific language (possibility to filter book format, ex: paperback\ebook\audiobook\...)
| 2019.02.03  | 2.0 | Bookshelves viewer (added conditions between shelves buttons "AND\OR", and possibility to and customizazion of shelves names display, added rating and authors filters)
| 2019.02.08  | 2.1 | Bookshelves viewer (added num pages filter, and search book and reset filter buttons)
| 2019.03.11  | 2.2 | Bookshelves viewer (authors sorted by books number and then by name)
| 2021.12.30  | 2.3 | Bookshelves viewer (added "Create report by year" functionality)
| 2022.01.01  | 2.4 | Bookshelves viewer (substitution of num.pages from other editions for audiobook\undedined pages)
| 2022.01.03  | 2.5 | Bookshelves viewer (added color scale background on counters)
| 2022.01.30  | 2.5.1 | Bookshelves viewer (analyze bookshelves of other user, with the exception of shelves distribution)
| 2022.07.15  | 2.5.2 | Bookshelves viewer (added monthes filter)
| 2023.01.29  | 2.6 | Book page (Find Italian[other languages] Editions of current book -> now compatible with new goodreads book page version)
| 2023.02.06  | 2.6.1 | Book page (Find Italian[other languages] Editions of current book -> button "Switch to" available also on "Current readings books")
| 2023.02.07  | 2.6.2 | Authors  page (Find Italian[other languages] Editions of current books -> enabled with the new goodreads book version
| 2025.01.14  | 2.6.3 | Bookshelves viewer (improvement on substitution of num.pages from other editions for audiobook\undedined pages)
| 2026.10.24  | 2.6.4 | Bookshelves viewer (support for decimal ratings, rounded down to the lower integer)
| 2026.10.25  | 2.6.5 | Citations (alphabetical order, sequential navigation, cookie persistence, author selector and expandable list; JSON embedded in minified distribution)
| 2026.12.11  | 3.0.0 | Bookshelves viewer (num.pages on other editions: audiobooks detected by edition format, also without "f_audiobook" shelf; only 1 request per book, using the editions page filtered by language; Paperback\Hardcover editions preferred; pages with thousands separator; max requests per minute, with automatic pause\resume when goodreads blocks requests)
| | | Bookshelves viewer (shelves tree view with collapsible groups; sort books by clicking on column header; tooltip with bigger cover and book info)
| | | Book page (Find Italian[other languages] Editions -> sort by year\publisher)
| | | Replace books on list to specific language (on page *Shelf*; red icon reset on new replacement)
| | | Menu (version number opens versions history, "?" button opens documentation)
***


# <a name="bugs">:hear_no_evil: Known limitations and bugs :bug:</a>
* It works only on *desktop version* of the site
* Layout is verified only for window larger than 600px
***


# <a name="devarea">:construction: Developers area</a>
See [DEVELOPERS.md](DEVELOPERS.md) (source files, build, next steps).
