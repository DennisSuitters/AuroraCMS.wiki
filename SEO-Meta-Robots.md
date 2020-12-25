<div class="col-10 m-5 p-3">
  <h1>SEO - Meta Robots</h1>
  <h2>What are robot meta tags?</h2>
  <p>Robots meta directives (sometimes called "meta tags") are pieces of code that provide crawlers instructions for how to crawl or index web page content. Whereas <a href="https://moz.com/learn/seo/robotstxt">robots.txt</a> file directives give bots suggestions for how to crawl a website's pages, robots meta directives provide more firm instructions on how to crawl and index a page's content.</p>
  <p>There are two types of robots meta directives: those that are part of the HTML page (like the meta robotstag) and those that the web server sends as HTTP headers (such as x-robots-tag). The same parameters (i.e., the crawling or indexing instructions a meta tag provides, such as "noindex" and "nofollow" in the example above) can be used with both <a href="https://developers.google.com/webmasters/control-crawl-index/docs/robots_meta_tag">meta robots and the x-robots-tag</a>; what differs is how those parameters are communicated to crawlers.</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/parameters.png" alt="parameters.png" style="max-width: 100%;">
  </figure>
  <p>Meta directives give crawlers instructions about how to crawl and index information they find on a specific webpage. If these directives are discovered by bots, their parameters serve as strong suggestions for crawler indexation behavior. But as with <a href="https://moz.com/learn/seo/robotstxt">robots.txt files</a>, crawlers don’t have to follow your meta directives, so it’s a safe bet that some malicious web robots will ignore your directives.</p>
  <p>Below are the parameters that search engine crawlers understand and follow when they’re used in robots meta directives. The parameters are not case-sensitive, but do note that it is possible some search engines may only follow a subset of these parameters or may treat some directives slightly differently.</p>
  <h2>Indexation-controlling parameters:</h2>
  <ul>
    <li>Noindex: Tells a search engine not to index a page.</li>
    <li>Index: Tells a search engine to index a page. Note that you don’t need to add this meta tag; it’s the default.</li>
    <li>Follow: Even if the page isn’t indexed, the crawler should follow all the links on a page and pass <a href="https://moz.com/learn/seo/what-is-link-equity">equity</a> to the linked pages.</li>
    <li>Nofollow: Tells a crawler not to follow any links on a page or pass along any link equity.</li>
    <li>Noimageindex: Tells a crawler not to index any images on a page.</li>
    <li>None: Equivalent to using both the noindex and nofollow tags simultaneously.</li>
    <li>Noarchive: Search engines should not show a cached link to this page on a SERP.</li>
    <li>Nocache: Same as noarchive, but only used by Internet Explorer and Firefox.</li>
    <li>Nosnippet: Tells a search engine not to show a snippet of this page (i.e. meta description) of this page on a SERP.</li>
    <li>Noodyp/noydir [OBSOLETE]: Prevents search engines from using a page’s <a href="https://en.wikipedia.org/wiki/DMOZ">DMOZ</a> description as the SERP snippet for this page. However, DMOZ was retired in early 2017, making this tag obsolete.</li>
    <li>Unavailable_after: Search engines should no longer index this page after a particular date.</li>
  </ul>
  <h2>Types of robots meta directives</h2>
  <p>There are two main types of robots meta directives: the meta robots tag and the x-robots-tag. Any parameter that can be used in a meta robots tag can also be specified in an x-robots-tag.</p>
  <p>We’ll talk about both the meta robots and x-robots tag directives below.</p>
  <h3>Meta robots tag</h3>
  <p>The meta robots tag, commonly known as "meta robots" or colloquially as a "robots tag," is part of a web page’s HTML code and appears as code elements within a web page’s </p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/meta-robots-example.png" alt="meta-robots-example.png" style="max-width: 100%;">
  </figure>
  <h4>Code sample:</h4>
  <pre><code>&lt;meta name="robots" content="[PARAMETER]"&gt;</code></pre>
  <p>While the general </p>
  <pre><code>&lt;meta name="robots" content="[PARAMETER]"&gt;</code></pre> tag is standard, you can also provide directives to specific crawlers by replacing the "robots" with the name of a specific user-agent. For example, to target a directive specifically to Googlebot, you’d use the following code:<p></p>
  <pre><code>&lt;meta name="googlebot" content="[DIRECTIVE]"&gt;</code></pre>
  <p>Want to use more than one directive on a page? As long as they’re targeted to the same "robot" (user-agent), multiple directives can be included in one meta directive – just separate them by commas. Here’s an example:</p>
  <pre><code>&lt;meta name="robots" content="noimageindex, nofollow, nosnippet"&gt;</code></pre>
  <p>This tag would tell robots not to index any of the images on a page, follow any of the links, or show a snippet of the page when it appears on a SERP.</p>
  <p>If you’re using different meta robots tag directives for different search user-agents, you’ll need to use separate tags for each bot.</p>
  <h2>X-robots-tag</h2>
  <p>While the meta robots tag allows you to control indexing behavior at the page level, the x-robots-tag can be included as part of the HTTP header to control indexing of a page as a whole, as well as very specific elements of a page.</p>
  <p>While you can use the x-robots-tag to execute all of the same indexation directives as meta robots, the x-robots-tag directive offers significantly more flexibility and functionality that the meta robots tag does not. Specifically, the x-robots permits the use of regular expressions, executing crawl directives on non-HTML files, and applying parameters at a global level.</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/Picture1.png" alt="Picture1.png" style="max-width: 100%;">
  </figure>
  <p>To use the x-robots-tag, you’ll need to have access to either your website’s header .php, .htaccess, or server access file. From there, add your specific server configuration’s x-robots-tag markup, including any parameters. <a href="https://yoast.com/x-robots-tag-play/">This article</a> provides some great examples of what x-robots-tag markup looks like if you’re using any of these three configurations.</p>
  <p>Here are a few use cases for why you might employ the x-robots-tag:</p>
  <ul>
    <li>Controlling the indexation of content not written in HTML (like flash or video)</li>
    <li>Blocking indexation of a particular element of a page (like an image or video), but not of the entire page itself</li>
    <li>Controlling indexation if you don’t have access to a page’s HTML (specifically, to the  section) or if your site uses a global header that cannot be changed</li>
    <li>Adding rules to whether or not a page should be indexed (ex. If a user has commented over 20 times, index their profile page)</li>
  </ul>
  <h2>SEO best practices with robots meta directives</h2>
  <ul>
    <li>All meta directives (robots or otherwise) are discovered when a URL is crawled. This means that if a robots.txt file disallows the URL from crawling, any meta directive on a page (either in the HTML or the HTTP header) will not be seen and will, effectively, be ignored.</li>
    <li>In most cases, using a meta robots tag with parameters "noindex, follow" should be employed as a way to to restrict crawling or indexation instead of using robots.txt file disallows.</li>
    <li>It is important to note that malicious crawlers are likely to completely ignore meta directives and as such, this protocol does not make a good security mechanism. If you have private information that you don’t want to make publicly searchable, choose a more secure approach, such as password protection, to keep visitors from viewing confidential pages.</li>
    <li>You do not need to use both meta robots and the x-robots-tag on the same page – doing so would be redundant.</li>
  </ul>
</div>
