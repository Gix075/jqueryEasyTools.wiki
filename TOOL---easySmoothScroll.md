#USAGE
This tool provides a *smooth scroll* to each elements inside the page. This tool provides also a *"back top"* button to scroll page to the top.

### Simple usage
You can use *easySmoothScroll* simply adding **".scroll"** class to a link element and place the id of your target elements as a value of the link *href* attribute.
```html
<a href="#targetId" class="scroll">SmootScroll Link</a>
```

```html
<body>
    <a href="#targetId" class="scroll">SmootScroll Link</a>
    [...]
    <section id="targetId">...</div>

    <script src="jquery.min.js"></script>
    <script src="easySmoothScroll.min.js"></script>
    <script>
        $(document).ready(function(){
            easySmoothScroll()
        });
    </script>
</body>
```