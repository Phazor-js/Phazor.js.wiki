## 💖 Installing
Recommended script for 100% work
```HTML
<script>
var importpjs = document.createElement('script');
importpjs.src = "https://pjs.boomhost.ml/pjs/stable.js";
importpjs.onload = function () {
    // You script will be here
};
document.head.appendChild(importpjs);
</script>
```
## ⚙️ Scripting
You can make own scripta with all other plugins in onload function
But here is phazor script.

```JS
pjs.alert('This is popup window')
pjs.clog('this is console log')
```
Paste script with phazor only in onload function (u can use other import version but we recommend this)
Done