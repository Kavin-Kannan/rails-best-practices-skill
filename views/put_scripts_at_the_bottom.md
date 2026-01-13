# Put scripts at the bottom

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/08/30/put-scripts-at-the-bottom/)

**Original Article Date**: 30 Aug 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

By default rails layout, our application loads javascripts before rendering pages.

    <html>
      <head>
        ......
        <%= javascript_include_tag 'jquery', 'rails', 'jquery.autocomplete', 'prettify', 'wmd', 'application' %>
      </head>
      ......
    </html>

To speed up the pages render, we can juts move the javascripts to the bottom of body.

    <html>
      <head>
        ......
      </head>
      <body>
        ......
        <%= javascript_include_tag 'jquery', 'rails', 'jquery.autocomplete', 'prettify', 'wmd', 'application' %>
      </body>
    </html>

Now the web pages will be displayed to users first, then load javascripts, the pages render much faster. But it depends on your application, not all the javascripts can be put at the bottom, be careful.

Be attention you should always put the third party javascript at the bottom, why? Because third-party javascripts may be slow to load. More important, you website will be "broken" (very very very slow to render) due to loading javascripts from a remote site which goes down. For example, our website has a tweet button, the widget code copied from twitter website is as follows

    <a href="http://twitter.com/share" class="twitter-share-button"
      data-text="Rails Best Pracitces" data-url="http://rails-bestpractices.com"
      data-count="horizontal" data-via="railsbp">Tweet</a>
    <script type="text/javascript" src="http://platform.twitter.com/widgets.js"></script>

At first, we put the widget code at the top of body element, but we found it always slow down the pages render and sometimes "break" the website. So we decided to put the javascript at the bottom.

    <body>
      <a href="http://twitter.com/share" class="twitter-share-button"
        data-text="Rails Best Pracitces" data-url="http://rails-bestpractices.com"
        data-count="horizontal" data-via="railsbp">Tweet</a>
      ......
      <script type="text/javascript" src="http://platform.twitter.com/widgets.js"></script>
    </body>

So the twitter widget javascript never slows down and breaks the web pages render. We do the same thing for addthis javascript.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

view, performance, assets, javascript
