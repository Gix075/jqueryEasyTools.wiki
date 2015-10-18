#USAGE
This tool provides a smooth scroll to an element inside the page.<br>

### Simple usage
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