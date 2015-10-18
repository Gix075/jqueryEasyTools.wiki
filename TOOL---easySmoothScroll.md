#USAGE
This tool provides a *smooth scroll* to each elements inside the page. This tool provides also a *"back top"* button to scroll page to the top.

## Install and initialize
```html
<script src="jquery.min.js"></script>
<script src="easySmoothScroll.min.js"></script>
<script>
    $(document).ready(function(){
        easySmoothScroll()
    });
</script>
```

## Simple usage
You can use *easySmoothScroll* simply adding **".scroll"** class to a link element and place the id of your target elements as a value of the link *href* attribute.
```html
<a href="#targetId" class="scroll">SmootScroll Link</a>
[...]
<section id="targetId">...</div>
```

## Customize
It's possible to customize **speed**, **offset** and **class names** by function options.

```javascript
$(document).ready(function(){
    easySmoothScroll({
        element: '.scroll',
        speed: 500,
        offset: 0,
        backTopElement: '.back-top',
    });
});
```
 