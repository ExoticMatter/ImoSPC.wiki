This tutorial will walk you through the task of creating a basic SPC player.

(This tutorial is under construction and therefore incomplete.)

The script
----------
First off, you’ll need the following files from [the bin](../../tree/master/bin), and they should be in the same folder:
- **imospc.js**
- **imo-fl.swf**
- **imo-w-unzip.js**
- **imo-w-spc.js**

And then you need to add the script to the page, like so:

```html
<script type="text/javascript" src="url/to/imospc.js"></script>
```

The UI
------
For this tutorial, jQuery and jQuery UI will be used. (jQuery and jQuery UI were chosen here for simplicity. Feel free to substitute them for whatever frameworks you want. You can even use no frameworks if that’s what you like.)

If you are completely new to jQuery UI, you might wish to read [this tutorial](http://learn.jquery.com/jquery-ui/getting-started/) first.

To use jQuery UI, you need the following scripts and stylesheet in your document’s `<head>` section:
```html
<link rel="stylesheet" href="//ajax.googleapis.com/ajax/libs/jqueryui/1.10.4/themes/smoothness/jquery-ui.css" />
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="//ajax.googleapis.com/ajax/libs/jqueryui/1.10.4/jquery-ui.min.js"></script>
```
Now you need a UI. Add this to your document’s `<body>` section:
```html
<!-- #nowPlaying will contain the title of the playing track. -->
<div class="ui-widget-header ui-corner-top">Now Playing: <span id="nowPlaying">(nothing)</span></div>
<table class="ui-widget-header ui-corner-all" display="inline: block">
  <tr>
    <td class="btngroup">
      <!-- These are the playback buttons. -->
      <button id="first">First</button>
      <button id="previous">Previous</button>
      <button id="play">Play</button>
      <button id="stop">Stop</button>
      <button id="next">Next</button>
      <button id="last">Last</button>
    </td>
    <td style="width: 100%">
      <!-- This is the seek bar. -->
      <div id="seek"></div>
    </td>
    <td class="btngroup">
      <!-- This is the volume control. -->
      <div id="volume"></div>
    </td>
  </tr>
</table>
```
