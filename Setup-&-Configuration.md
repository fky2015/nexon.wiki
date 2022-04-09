# Minimal Setup

**Please note that Nexon is compatible with [Starter Kit][StarterKit].**

It's a good start to read [Starter Kit's README][StarterKit].

# Optional Settings

In this section, the wiki will explain to you every optional config and the way to use them.

## Google Analytics Support 

Just set `NEXT_PUBLIC_GA_ID` in your Vercel settings.

## How to change the number of columns on the gallery view? [#17](https://github.com/fky2015/nexon/issues/17)

The max number of columns of gallery view is defined in `notion.css`:

```css
@media (min-width: 640px) {
  .notion-gallery-grid {
    grid-template-columns: repeat(auto-fill, minmax(calc(720px / $NUMBER), 1fr)); /* $NUMBER = [1, 2, 3, 4 ...] */
  }
}
```

`$NUMBER` indicates the number of columns. You may change the number you want.




// TODO

[StarterKit]: https://github.com/transitive-bullshit/nextjs-notion-starter-kit