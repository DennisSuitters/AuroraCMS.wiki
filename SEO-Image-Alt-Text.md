<div class="col-10 m-5 p-3">
  <h1>SEO - Image Alt Text</h1>
  <h3>What is Alt Text?</h3>
  <p>Alt text (alternative text), also known as "alt attributes", “alt descriptions", or technically incorrectly as "alt tags,” are used within an HTML code to describe the appearance and function of an image on a page.</p>
  <h3>Alt text uses:</h3>
  <p>1. Adding alternative text to photos is first and foremost a principle of web accessibility. Visually impaired users using screen readers will be read an alt attribute to better understand an on-page image.</p>
  <p>2. Alt tags will be displayed in place of an image if an image file cannot be loaded.</p>
  <p>3. Alt tags provide better image context/descriptions to search engine crawlers, helping them to index an image properly.</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-8.png" alt="Alt text example" title="Alt text example" style="max-width: 100%;">
    <figcaption class="text-muted">The highlighted text shows the alt text (alt attribute) of the image at left.</figcaption>
  </figure>
  <h3>Alt Text Example</h3>
  <pre><code>&lt;img src="pupdanceparty.gif" alt="Puppies dancing"&gt;</code></pre>
  <h3>Optimal Alt Text Format</h3>
  <p>The best format for alt text is sufficiently descriptive but doesn't contain any spammy attempts at keyword stuffing. If you can close your eyes, have someone read the alt text to you, and imagine a reasonably accurate version of the image, you're on the right track.</p>
  <p>Let's look at a few examples of alt text for this image of a delicious-looking stack of blueberry pancakes:</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-3.png" alt="pancake alt tag example" style="max-width: 100%;">
  </figure>
  <p>Okay:</p>
  <pre><code>&lt;img src="pancakes.png" alt="pancakes"&gt;</code></pre>
  <p>This alt text is only "okay" because it's not very descriptive. Yes, this is an image of a stack of pancakes. But, there's more to be said about this image.</p>
  <p>Good:</p>
  <pre><code>&lt;img src="pancakes.png" alt="Stack of blueberry pancakes with powdered sugar"&gt;</code></pre>
  <p>This alt text is a better alternative because it is far more descriptive of what's in the image. This isn't just a stack of "pancakes" (as the first alt text example demonstrated); it's a stack of blueberry pancakes with a dusting of powdered sugar!</p>
  <p>Not recommended:</p>
  <pre><code>&lt;img src="pancakes.png" alt=""&gt;</code></pre>
  <p>or</p>
  <pre><code>&lt;img src="pancakes.png" alt="pancake pancakes pan cake hotcakes hotcake breakfast food best breakfast top breakfasts breakfast recipes pancake recipe"&gt;</code></pre>
  <p>Neither of these examples are recommended. The first line of code actually doesn't contain any alt text at all (notice the quotes are empty), while the second example demonstrates keyword stuffing in alt text.</p>
  <h3>Why is Alt Text Important?</h3>
  <h4>1. Accessibility</h4>
  <p>Alt text is a tenet of <a href="https://www.w3.org/standards/webdesign/accessibility">accessible web design</a>. Its original (and still primary) purpose is to describe images to visitors who are unable to see them. This includes screen readers and browsers that block images, but it also includes users who are sight-impaired or otherwise unable to visually identify an image. Including alt text with your images ensures all users, regardless of visual ability, can appreciate the content on your site.</p>
  <h4>2. Image SEO</h4>
  <p>Using alt text on your images can make for a better user experience, but it may also help earn you both explicit and implicit SEO benefits. Along with implementing image title and file naming best practices, including alt text may also contribute to image SEO.</p>
  <p>While search engine image recognition technology has vastly improved over the years, search crawlers still can't "see" the images on a website page like we can, so it's not wise to leave the interpretation solely in their hands. If they don't understand, or get it wrong, it's possible you could either rank for unintended keywords or miss out on ranking altogether.</p>
  <p>Here's an example: Google might see the following image and be able to decipher that it's a man wearing a tie and glasses, sitting at a desk.</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-4.png" alt="alt-tag-image-4.png" style="max-width: 100%;">
    <figcaption class="text-muted">Jim Halpert from The Office (US version)</figcaption>
  </figure>
  <p>If you're trying to rank for "Jim Halpert's impersonation of Dwight Schrute," though, you'll need to lend the search engine a helping hand.</p>
  <p>In that sense, alt text offers you another opportunity to include your target keyword. With on-page keyword usage still pulling weight as a <a href="https://moz.com/search-ranking-factors/correlations#1">search engine ranking factor</a>, it's in your best interest to create alt text that both describes the image and, if possible, includes a keyword or keyword phrase you're targeting.</p>
  <h3>How do I write good alt text?</h3>
  <ol>
    <li>Describe the image as specifically as possible. Alt text is, first and foremost, designed to provide text explanations of images for users who are unable to see them. if an image truly doesn't convey any meaning/value and is just there for design purposes, it should live within the CSS, not HTML.</li>
    <li>Keep it (relatively) short. The most popular screen readers cut off alt text at around 125 characters, so it's advisable to keep it to that character count or less.</li>
    <li>Use your keywords Alt text provides you another opportunity to include your target keyword on a page, and thus another opportunity to signal to search engines that your page is highly relevant to a particular search query. While your first priority should be describing and providing context to the image, if it makes sense to do so, include your keyword in the alt text of at least one image on the page.
    </li>
    <li>Avoid keyword stuffing. Google won't dock you points for poorly written alt text, but you'll be in trouble if you use your alt text as an opportunity to stuff as many relevant keywords as you can think of into it. Focus on writing descriptive alt text that provides context to the image and if possible, includes your target keyword, and leave it at that.</li>
    <li>Don't use images as text. This is less of an alt text-specific best practice and more of a general SEO-friendly web development tenet. Because search engines can't read text within your images, you should avoid using images in place of words. If you must do so, explain what your photo says within your alt text.</li>
    <li>Don't include "image of," "picture of," etc. in your alt text. It's already assumed your alt text is referring to an image, so there's no need to specify it.</li>
    <li>Don’t forget longdesc="". Explore using the longdesc="" tag for more complex images that require a longer description.</li>
    <li>Don’t neglect form buttons. If a form on your website uses an image as it’s “submit” button, give it an alt attribute. Image buttons should have an alt attribute that describes the function of the button like, "search", "apply now", “sign up,” etc.</li>
  </ol>
  <h3>What does good alt text look like?</h3>
  <p>Let's take a look at a couple examples of alt text in action:</p>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-5.png" alt="alt-tag-image-5.png" style="max-width: 100%;">
  </figure>
  <p>Okay alt text:</p>
  <pre><code>&lt;img src="bird.png" alt="Rooster"&gt;</code></pre>
  <p>Better alt text:</p>
  <pre><code>&lt;img src="bird.png" alt="Rooster crowing"&gt;</code></pre>
  <p>Best alt text:</p>
  <pre><code>&lt;img src="bird.png" alt="Red-crested rooster crowing"&gt;</code></pre>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-6.png" alt="alt-tag-image-6.png" style="max-width: 100%;">
  </figure>
  <p>Okay alt text:</p>
  <pre><code>&lt;img src="escalator.jpg" alt="man on escalator"&gt;</code></pre>
  <p>Better alt text:</p>
  <pre><code>&lt;img src="escalator.jpg" alt="man walking on escalator"&gt;</code></pre>
  <p>Best alt text:</p>
  <pre><code>&lt;img src="escalator.jpg" alt="man wearing backpack walking down escalator"&gt;</code></pre>
  <figure class="mb-3">
    <img src="https://raw.githubusercontent.com/wiki/DiemenDesign/AuroraCMS/images/alt-tag-image-7.png" alt="alt-tag-image-7.png" style="max-width: 100%;">
  </figure>
  <p>Okay alt text:</p>
  <pre><code>&lt;img src="kwe.png" alt="kw explorer"&gt;</code></pre>
  <p>Better alt text:</p>
  <pre><code>&lt;img src="kwe.png" alt="keyword research in Keyword Explorer"&gt;</code></pre>
  <p>Best alt text:</p>
  <pre><code>&lt;img src="kwe.png" alt="Moz Keyword Explorer tool for SEO keyword research"&gt;</code></pre>
</div>
