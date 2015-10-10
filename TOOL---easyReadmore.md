# USAGE

**easyReadmore** is included in *jqueryEasyTools* pack, but can use it also in "stand-alone" mode installing only the files inside the directory:
```
tool/easy-readmore/dist/
```
### Installation

```html
<script src="jquery.min.js"></script>
<script src="[path-to]/easy-readmore/dist/js/easyReadmore.pack.min.js"></script>
```

### Markup
```html
<div class="readmore-wrapper">
    <h3>ReadMore Example</h3>
    <p>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        <a href="#" class="readmore open">Read More</a>
    </p>
    <p class="readmore-hidden">
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        Lorem ipsum dolor si amet, Lorem ipsum dolor si amet, Lorem ipsum dolor si amet<br>
        <a href="#" class="readmore close">Close</a>
    </p>
</div>
```
###Javascript
```javascript
$(document).on('ready', function() {
    easyReadmore();
});
```
