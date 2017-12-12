# Panels

Less Cheatsheet for Panel Elements

## Context-based Panels

We implemented context-based Panels. Following we show you how you can use it in the HTML structure and simply in your Less files (if you don't want to harcode it in your HTML structure). Let's begin.

You can simply create a Basic Panel with the following code.

``` html
<div class="panel">
     <h3 class="panel--title is--underline">Panel title</h3>
     <div class="panel--body is--wide">Panel body</div>
</div>
```

As far as good. Now we want to have a colored Panel with the Primary color of our Theme.
Just add **primary** to the panel class. like that:

``` html
<div class="panel primary">
     <h3 class="panel--title is--underline">Panel title</h3>
     <div class="panel--body is--wide">Panel body</div>
</div>
```

It's colored! You can also add **secondary**, **danger**, **warning**, **success** instead of primary for several contexts. *Note: Of course you can only add one context class to the Panel. Not all)*