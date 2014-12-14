### Simple Init *(plugin with default options)*

```javascript
$(document).ready(function(){
  $('#element').introLoader();
});
```
## OPTIONS
Plugin option are divided in two groups: **animation** and **spinJs**

### Animation Options
Example of animation options usage
```javascript
$(document).ready(function(){
  $('#element').introLoader({
       animation: { 
          name: 'simpleLoader', //animation name
          options: { 
              effect:'slideUp', //animation effect
              ease: "easeInOutCirc", //easing
              style: 'dark', //css style
              stop: true, //auto intro page stop (on window load)
              fixed: true, //position:fixed;
              delayTime: 1000, //delay time before animation start
              animationTime: 500 //duration
          } 
  }
});
```