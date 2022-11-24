When you first load Reddit without a template for the given page, you may see a
"No template found" error. The following guide will help you create one.

We'll start with the Subreddit view then work our way into Comments. Click the
extension's icon in your browser to open the editor. You'll see two tabs: HTML
and CSS. Change views by switching the View dropdown on the HTML tab. Don't
worry about the CSS tab quite yet, we'll get there after adding some HTML.

HTML is compiled using a templating language called
[Handlebars](https://handlebarsjs.com/). This guide will show you the basics but
feel free to check out their documentation for more info. Let's get to it.

## Subreddit view

First, navigate to the Reddit homepage (https://reddit.com or
https://old.reddit.com) or any subreddit. With the Subreddit view selected on
the HTML tab, paste the following content into the text editor then click Save.

```hbs
<div class="page-layout">
  <header class="page-header">
    Reddit
    {{#each subreddits}}
      <a
        class="subreddit"
        href="//{{../config.hostname}}/{{this.to}}"
      >
        {{this.text}}
      </a>
    {{/each}}
  </header>
  <ol class="post-list">
    {{#each data.data.children}}
      <li class="post-result">
        <a
          class="post-result__title"
          href="{{this.data.permalink}}"
        >
          {{{this.data.title}}}
        </a>
        <div class="post-result__meta">
          {{this.data.ups}}
          points by
          <a href="/user/{{this.data.author}}">
            {{this.data.author}}
          </a>
          {{prettyDate this.data.created_utc}}
          |
          <a href="{{this.data.permalink}}">
            {{this.data.num_comments}}
            comments
          </a>
        </div>
      </li>
    {{/each}}
  </ol>
</div>
```

You should see a very basic page with a header and list of posts. It's not very
pretty yet, let's add some styles.

## Styles

Select the CSS tab, paste in the following content then click Save.

```css
.page-layout {
  width: 75%;
  margin-left: auto;
  margin-right: auto;
}

.page-header {
  display: flex;
  align-items: center;
  padding: 1rem;
  background-color: orange;
  color: black;
  overflow: hidden;
}

.page-header img {
  width: 24px;
  height: 24px;
  margin-right: 3px;
}

.page-header .subreddit {
  margin: 0 3px;
}

.post-list {
  background-color: lightGray;
  padding: 1rem;
}

.post-result {
  margin-bottom: 0.5rem;
}
```

That's looking better! If you click into a post at this point to see its
comments, you'll see another "No template found" error. Let's remedy that.

## Comments - Layout

Click into any post title to navigate to its comments page. Select the Comments
view on the HTML tab and paste the following content into the Layout field.

```hbs
<div class="page-layout">
  <header class="page-header">
    Reddit
    {{#each subreddits}}
      <a
        class="subreddit"
        href="//{{../config.hostname}}/{{this.to}}"
      >
        {{this.text}}
      </a>
    {{/each}}
  </header>
  <div class="page-layout__body">
    <div class="post-list">
      {{#with data.post.data.children.0.data}}
        <div class="post-layout__title">
          {{{title}}}
        </div>
        {{#if thumbnail}}
          <div class="post-result__thumbnail">
            <a href="{{url}}">
              <img src="{{thumbnail}}" />
            </a>
          </div>
        {{/if}}
      {{/with}}
    </div>
    <div class="comments-layout">
      {{#with data.comments.data}}
        <div class="comments-layout__container">
          {{> comments}}
        </div>
      {{/with}}
    </div>
  </div>
</div>
```

## Comments - Partial

With your Comments layout in place, paste the following into the Partial input
then click Save.

```hbs
{{#each children}}
  <div class="comments-partial">
    {{#if data.author}}
      <div class="comments-partial__title">
        • {{data.author}} {{prettyDate data.created_utc}}
      </div>
    {{/if}}
    <div class="comments-partial__body">
      {{{data.body}}}
    </div>
    {{#with data.replies.data}}
      <div class="comments-partial__children">
        {{> comments}}
      </div>
    {{/with}}
  </div>
{{/each}}
```

Alright, now we have some comments on the page. Time to give them some style.

## Comments - Style

Select the CSS tab again and paste the following onto the end of the existing
styles and save.

```css
.comments-layout {
  background-color: lightGray;
}

.comments-partial {
  padding: 0 1rem;
}

.comments-partial__body {
  margin: 0 0 0.4rem 0.6rem;
}

.comments-partial__children {
  margin-left: 2rem;
}
```

You've successfully built your first theme! We've kept things very basic for
this guide but there are lots of options available. Review the
[Template API](https://github.com/dan-lovelace/reddit-theme-studio/wiki/Template-API)
docs or check out pre-made themes in the `packages/core/src/themes` directory.