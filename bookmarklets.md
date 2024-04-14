# Bookmarklets

To save a bookmarklet, create a new bookmark in your web browser, and put this code in the location field prepended with `javascript:`, so if the code/bookmarklet code is `xyz()`, then the bookmark location is `javascript:xyz()`

# ChatGPT

## Extract prompts and answers

```js

```

## Extract prompts

```js
var prompts_text = [
    ...document.querySelectorAll(
        "div.w-full > div:nth-child(1) > div:nth-child(1) > div:nth-child(2) > div:nth-child(2) > div:nth-child(1) > div:nth-child(1) > div:nth-child(1)"
    )
].filter(
    v => v.className===''
).map(q => q.innerHTML).reduce(
    (o,n) => `${o}\n\n${n}`
    ,"");
alert(`${prompts_text}`);

```

## Extract answers

```js

```
