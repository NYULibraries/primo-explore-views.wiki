## CSS recipes

### Application colors

Following [this recipe from ExLibris](https://github.com/ExLibrisGroup/primo-explore-package/tree/master/VIEW_CODE/css#css-recipe-1---color-scheme-starting-from-august-2016-release) we can create a color scheme.

Create or opening existing file in the view folder `colors.json`:

```js
{
  "primary": "#57068c",
  "secondary" : "#42056a",
  "backgroundColor" : "white",
  "links": "#027bc2",
  "warning": "#c50f3c",
  "positive": "#799a05",
  "negative": "#0aa3fc",
  "notice": "#e08303"
}
```

From the root of the `primo-explore-devenv` project run the following:

```
gulp app-css --view VIEW_CODE
```

Where `VIEW_CODE` is the name of the view subfolder. This should create a file at `VIEW_CODE/css/app-colors.css` with new styles keying off the `primary` color.

### Disable login

```css
prm-alert-bar,
prm-user-area {
  display: none !important;
}
```

### Hide language settings

```css
prm-user-area .user-language,
prm-change-lang,
.overlay-menu-item prm-icon[icon-definition="earth"] {
  display: none;
}

```

### Disable built-in e-Shelf

```css
.pin-button,
prm-favorites-labels,
prm-search-bookmark-filter a[aria-label='Go to my favorites'],
prm-search-bookmark-filter a[aria-label="nui.favorites.goFavorites.tooltip"],
prm-favorites md-tab-item:first-child {
  display: none !important;
}
```

If you've changed the Back Office value of `nui.favorites.goFavorites.tooltip` then make sure you change the value of `Go to my favorites` to the new value.

### Hide tags

https://knowledge.exlibrisgroup.com/Primo/Knowledge_Articles/How_to_disable_the_tags_in_Primo_classic_and_new_UI

```css
[aria-label="Tags"],
#tags {
  display: none;
}
```

### Hide Browse button from main mainmenu

```css
a.md-button[aria-label="Browse"],
a.md-button[aria-label="mainmenu.label.Browse"] {
  display: none;
}
```

### Disable availability links

```css
/* Hide Get It section from Full View */
[aria-label="Get It"],
[id^='getit_link1_'] {
  display: none;
}

/* Hide availability links from brief and full results */
prm-brief-result-container prm-search-result-availability-line > *:not(:last-child),
prm-full-view prm-search-result-availability-line > *:not(:last-child),
prm-full-view prm-search-result-availability-line-after a.check-avail-link {
  display: none;
}

/* Hide OPAC info from full view, but not the section */
prm-opac > *:not(:last-child) {
  display: none;
}
```

### Hide Additional Options from full display

```css
/* Hide "Additional Services" section in full page view */
[aria-label="Additional Services"],
[id^='getit_link2'] {
  display: none;
}
```
