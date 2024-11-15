### Add a filter to the dots
Create a class '**dot_outline**' and apply it to the animation as class
```css
.dot_outline {
    /* Filter with the blue shadow */
    filter: drop-shadow(0px 0px 4px blue);
}
```

which results in:   
![Dot Outline Example](https://github.com/SKB-CGN/ioBroker.energiefluss-erweitert/blob/main/docs/images/css_dot_filter.png)   
If you want the shadow to blink, just use the animation example below.

### Blinking Icon/Text
Create a class '**blink_icon**' and an animation class '**pulse-ani-blink**' and apply it to the text or icon
```css
.blink_icon {
    /* Color of the Icon - use stroke, if you want to change the color of text */
    color: rgb(161,211,67)!important;

    /* Name of the animation for the filter/shadow */
    animation: pulse-ani-blink 3s linear infinite;
}

/* Animation timing for the shadow of the Icon/Text */
@keyframes pulse-ani-blink {
  50% {
    filter: drop-shadow(0px 0px 4px rgba(0, 0, 0, .175)) drop-shadow(0px 0px 4px rgba(0, 0, 0, .175)) drop-shadow(0px 0px 4px rgba(0, 0, 0, .175));
  }

  0%,
  100% {
    filter: drop-shadow(0px 0px 4px rgba(0, 0, 0, .175));
  }
}
```
which results in:   
![Blinking Icon](https://github.com/SKB-CGN/ioBroker.energiefluss-erweitert/blob/main/docs/images/css_icon_blink.gif)