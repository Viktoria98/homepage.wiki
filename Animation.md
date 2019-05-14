# Preloader
Connect such [preloader](https://viktoria98.github.io/homepage/) on your website or page you can not quite difficult. The first thing you need to do to implement the idea is, of course, insert HTML markup. This can be done, for example, in the header of the site. Paste anywhere, preferably immediately after the opening `body` tag. This is the main block with ID **p_prldr**, which will fill the entire screen and inside which you can arrange anything that a visitor sees before the page is fully loaded. Inside this block we will place the loading animation and text.

```
<div id="p_prldr">
      <div class="contpre">
        <span class="svg_anm">
          <svg version="1.1" id="L2" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px"
            viewBox="0 0 100 100" enable-background="new 0 0 100 100" xml:space="preserve">
          <circle fill="none" stroke="#fff" stroke-width="4" stroke-miterlimit="10" cx="50" cy="50" r="48"/>
            <line fill="none" stroke-linecap="round" stroke="#fff" stroke-width="4" stroke-miterlimit="10" x1="50" y1="50" x2="85" y2="50.5">
              <animateTransform 
                 attributeName="transform" 
                 dur="2s"
                 type="rotate"
                 from="0 50 50"
                 to="360 50 50"
                 repeatCount="indefinite" />
            </line>
            <line fill="none" stroke-linecap="round" stroke="#fff" stroke-width="4" stroke-miterlimit="10" x1="50" y1="50" x2="49.5" y2="74">
              <animateTransform 
                 attributeName="transform" 
                 dur="15s"
                 type="rotate"
                 from="0 50 50"
                 to="360 50 50"
                 repeatCount="indefinite" />
            </line>
          </svg>
        </span>
      </div>
    </div>
```

Next in the style file we set the display settings of our preloader.

```
#p_prldr {
    position: fixed;
    left: 0;
    top: 0;
    right:0;
    bottom:0;
    background: rgb(32, 32, 32);
    z-index: 30;
}
     
    .contpre small {font-size:25px;}
     
    .contpre {
    width: 250px;
    height: 100px;
    position: absolute;
    left: 48%;top: 48%;
    margin-left:-125px;
    margin-top:-75px;
    color:#000;
    text-align:center;
}
     
    #p_prldr .svg_anm {
    position: absolute;
    width: 100px;
    height: 100px;
    color: #000;
    margin: -16px 0 0 -16px;
}
```

The block with the **svg_anm** class is our animation. In my preloader, I use SVG graphics for animation. It can be scaled to the size you need and it looks realistic and cool. If you want, you can use some kind of GIF animation or just a static image, it all depends on your imagination.

To make it work, you need to add the preloader script itself, but first you need to make sure that you have jQuery included. If this is not done, add the following line to the header before the closing head or to the basement before the closing body:

```
<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.1/jquery.min.js"></script>  
```

After that insert the script itself.

```
<script type="text/javascript">$(window).on('load', function () {
    var $preloader = $('#p_prldr'),
        $svg_anm   = $preloader.find('.svg_anm');
    $svg_anm.fadeOut();
    $preloader.delay(500).fadeOut('slow');
});
</script>
```

If you did not change the id of the main block and the class of the block with animation, there is no need to change anything in the script. You can only configure one thing, namely the delay before the page is displayed. When the page loads, the block with animation disappears and the page content smoothly appears, but you can set another delay. In this script, it is equal to 500 milliseconds, that is, half a second, you can reduce it or, on the contrary, increase it if you need it.

# Scroling animation

To add scroling animation all you need is [Animate.css](https://daneden.github.io/animate.css/) and [Wow](https://github.com/graingert/wow).

1. Link to the [CSS animation library](https://daneden.github.io/animate.css/)

```
<link rel="stylesheet" href="css/animate.css">
```
2. Link and activate [wow.js](https://github.com/graingert/wow)

```
<script src="js/wow.min.js"></script>
<script>
    new WOW().init();
</script>
```

3. Add to element you want to animate classes `wow` and class from [Animate.css](https://daneden.github.io/animate.css/)
For example:

```
<span class="wow heartBeat"><em>2001</em></span>
```