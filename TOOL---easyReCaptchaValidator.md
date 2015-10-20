**easyReCaptchaValidator** is a validator for *Google ReCaptcha* security system. It works with javascript and php and it's very simple to use.
See below and usage example and read documentation to learn how integrate this tool on your site.

#USAGE

In order to install and use this tool, register your domain at [https://www.google.com/recaptcha/](https://www.google.com/recaptcha/) and generate *public and private keys*.<br>
**THIS STEP IS REQUIRED! WITHOUT KEYS YOU CAN'T LOAD AND VALIDATE RECAPTCHA!**


**easyReCaptchaValidator** is composed by 2 files and one demo page.

* js/easyReCaptchaValidator.js
* php/easyReCaptchaValidator.php
* demo.html

*demo.html* is a demo webpage that you can use as a test page to learn tool usage.<br>
**Note that the demo page will not work without a correct configuration.**


## Installation

Include the following javascript files. Remember that Google ReCaptcha API and jQuery are required!

```html
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
<script src="//code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="js/easyReCaptchaValidator.js"></script>
```