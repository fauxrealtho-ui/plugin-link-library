# Link Library for Micro.blog

Link Library turns the links already in your blog posts into a single page that visitors can search, sort, and filter. Every time Micro.blog rebuilds your site, the plug-in reads each post, pulls out the links that point to other websites, removes duplicates, and lists them with the page title, the site's domain, and the date of the post that linked to it.

You can see it running at [flotisserie](https://flotisserie.cool/link-archive/).

## What visitors can do

- Search by title, site, or URL
- Filter by the categories of the posts that contained the links
- Sort newest first, oldest first, or alphabetically
- Show 50, 100, or all links per page
- Click the date beside any link to open the post it came from

The table works with a keyboard and screen reader: sort buttons report their state, page changes keep focus in place, and the result count is announced after typing pauses.

## Install

1. In Micro.blog, go to **Plug-ins**, click **Find Plug-ins**, and install **Link Library**.
2. Create a new page (for example, "Links") and put this on its own line in the page body:

   ```
   {{< link-library >}}
   ```

3. Publish the page. The list appears after Micro.blog finishes rebuilding your site.

## Settings

**Other addresses for this blog.** The plug-in already leaves out links to your blog's current address. If you've used other addresses in the past (such as `yourname.micro.blog` or an old custom domain), list them here, separated by spaces, so links between your own posts stay out of the library.

## Notes

- Only links written as normal text links are collected. Links wrapped around images are skipped, and so are links to files you uploaded to Micro.blog.
- A link that appears in several posts is listed once, dated by the most recent post that contains it.
- The colors are set with CSS variables on `#links-embed` (`--le-text`, `--le-muted`, `--le-line`, `--le-link`, `--le-focus`, `--le-ctl`). You can override them in your blog's custom CSS.
- The link data is written into the page at build time, so a blog with thousands of links will produce a larger page.

## Version history

**1.0** First release.

## License

MIT. See LICENSE.
