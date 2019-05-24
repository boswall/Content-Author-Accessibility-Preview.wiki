For testing, I like to use the following page added in via the Gutenburg editor:

```html
<!-- wp:paragraph -->
<p>You should see some major accessibility issues with this page. </p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2></h2>
<!-- /wp:heading -->

<!-- wp:heading -->
<h2>Links:</h2>
<!-- /wp:heading -->

<!-- wp:list -->
<ul><li>empty link --&gt; <a href="#"></a></li><li><a href="https://wordpress.org/" target="_blank" rel="noreferrer noopener" aria-label="link that opens a new window (opens in a new tab)">link that opens a new window</a></li><li><a href="https://wordpress.org/" title="I have a title attribute">link that has the title attribute</a></li></ul>
<!-- /wp:list -->

<!-- wp:heading -->
<h2>Images:</h2>
<!-- /wp:heading -->

<!-- wp:image {"id":7} -->
<figure class="wp-block-image"><img src="https://placekitten.com/150/150" alt="" class="wp-image-7"/><figcaption>image with empty alt attribute</figcaption></figure>
<!-- /wp:image -->

<!-- wp:table -->
<table class="wp-block-table"><thead><tr><th> Empty heading cell --&gt; </th><th></th></tr></thead><tbody><tr><td>Empty data cell --&gt;</td><td></td></tr></tbody></table>
<!-- /wp:table -->
```