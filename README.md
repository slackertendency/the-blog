# the-blog

Live at https://slackertendency.github.io/the-blog/

## How the site is laid out

```
index.html            homepage (the list of posts)
style.css             shared look for the homepage and new posts
weather-oracle.html   first post (kept at its original address)
posts/
  _template/          copy this folder to start a new post
  my-new-post/        each new post gets its own folder...
    index.html        ...with its page
    image.png         ...and its images and videos next to it
```

## Adding a new post

1. Copy `posts/_template/` and rename the copy, e.g. `posts/rain-sounds/`.
   Use lowercase and dashes: the folder name becomes the address,
   e.g. `slackertendency.github.io/the-blog/posts/rain-sounds/`.
2. Open `index.html` inside it. Change the title, date, tags and text, and
   put your images and videos in the same folder.
3. Add it to the homepage: in the root `index.html`, copy one `<li>` block,
   paste it at the top of the list, and change it:

   ```html
   <li data-tags="sound, experiments">
       <a href="posts/rain-sounds/">Rain Sounds</a>
       <span class="post-date">Dec 2026</span>
   </li>
   ```
4. Upload the new folder and the updated `index.html` to GitHub.
   The live site updates in a minute or two.

## Tags

The tags are #personal, #sound, #experiments, #art and #writing.
A post's tags go in `data-tags` on its homepage line (without the #).
Clicking a tag on the homepage shows only those posts, and
`.../the-blog/#sound` links straight to the filtered list.
To add a new tag, copy one of the tag `<button>` lines in `index.html`.

Folders starting with `_` are not published by GitHub Pages, so the
template never shows up on the live site.
