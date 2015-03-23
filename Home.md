Migration from emoticons-js to embed-js
========================================

1. Plugin Name
--------------
Instead of
```javascript
$('#element').emoticons();
```
we now use
```javascript
$('#element').embedJS();
```

2. Google Developer Auth Key
----------------------------
Instead of the property ```ytAuthKey```, we use ```gdevAuthKey``` in which both Youtube Data API and Google Maps Embed API are turned on through [Google Developers console](http://console.developers.google.com)
