
At the time of instantiation, an AdPlayer acts in “sub” status and attempts to look for a top-most existing parent-player.  If no parent-player is found, the current AdPlayer becomes a “main” status and will host all other “sub” players that fall within its DOM hierarchy chain.

```yaml
<div id="ad-container">
  <script type="text/javascript">
    var adPlayerMain = new $ADP.AdPlayer('Test1', 'ad-container');  
  </script>
  
  <div id="ad-child">
    <script type="text/javascript">
        // adPlayerSub references adPlayerMain as parent
var adPlayerSub = new $ADP.AdPlayer('Test2', 'ad-child');  
    </script>
  </div>

</div>

```


The creation routine relies on the existence of a DOM Container/Reference to correctly determine whether an AdPlayer instance should act as a “main” or a “sub.”

```yaml
<div id="ad-container">
  <script type="text/javascript">
    var adPlayer = new $ADP.AdPlayer('Test', 'ad-container');  
  </script>
  <!-- Ad Tag / Creative -->
</div>
```

However, if a DOM container/reference cannot be set, AdPlayer will use a “document.write” statement as a starting reference for the creation routine.  It is recommended to always deliver a DOM reference/container along with the AdPlayer instance to avoid use of this fallback.

```yaml
<script type="text/javascript">
try {
  var adPlayer= new $ADP.AdPlayer('Test'); // No DOM reference set
  adPlayer.addPrivacyInfo('ADTECH', 'Message to pass.', 'http://optout.com');
} catch(e) {}

// AD Code here
</script>
```

### iFrame support

Through the use of "postMessage," which is supported in modern browsers, the creation routine is set up similar to the standard process.

```yaml
<div id="ad-containter">
  <script type="text/javascript">
    var adPlayer= new $ADP.AdPlayer('Test'); // No DOM reference set
    adPlayer.addPrivacyInfo('ADTECH', 'Message to pass.', 'http://optout.com');
  </script>
  <iframe id="tag-frame" width="300" height="250"></iframe>
</div>
```

In order to support an iFrame delivery approach in older browsers, a stub file is needed to allow cross-domain communication.  The AdPlayer package contains a stub file (apstub.html) that should be referenced to and installed on the web page host domain.

```yaml
<div id="ad-containter">
  <script type="text/javascript">
    var adPlayer= new $ADP.AdPlayer('Test'); // No DOM reference set
    adPlayer.addPrivacyInfo('ADTECH', 'Message to pass.', 'http://optout.com');

    // Friendly iFrame (stub file)
    document.write('<iframe id="friendlyIframe" width="300" height="250" border="0"></iframe>');
    document.getElementById('friendlyIframe').src = 'apstub.html#{"adloc":"http://www.adtagurl.com"}';
  </script>
</div>
```

AdPlayer allows the ability to use another player as a reference player.  This may be useful in situations where an AdPlayer needs to be targeted to another player outside its DOM hierarchy AdPlayer chain.

```yaml
<div id="ad-container">
  <script type='text/javascript'>
    var adPlayer = new $ADP.AdPlayer('Test', 'ad-container');  
  </script>
  <!-- Ad Tag / Creative -->
</div>
<!-- Page Content -->
<div id="ad-ref">
  <script type="text/javascript">
    var refPlayer = new $ADP.AdPlayer('RefTest', 'ad-ref', null, adPlayer);  
  </script>
  <!-- Ad Tag / Creative -->
</div>
```



For further details, Please see the API documentation.

