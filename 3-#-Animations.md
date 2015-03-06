jQueryIntroLoader provides some different kind of animations. Each animation uses both of commons and specific options.


##GLOBAL ANIMATION OPTIONS
On table below you can see the global options valid for all animations

Options | Type | Description | Default Value
------------ | ------------- | ------------- | -------------
**name** | [STRING] | *the animation name* | "simpleLoader"
**ease** | [STRING] | *the ease name (if you use "linear" no easing will be used)* | "linear"
**style** | [STRING] | *the css style name* | "light"
**exitFx** | [STRING]| *the animation used when plugin exit hiding its loader html element and show your site page* | "fadeOut"
**exitTime** | [INT] | *the time of exit animation* | 500
**delayBefore** | [INT] | *the delay time after window load and before the animation start* | 500
**delayAfter** | [INT] | *the delay time after animation* | 500

##"simpleLoader" Animation
This animation uses only global options

Options | Type | Accepted Values
------------ | ------------- | ------------- 
**ease** | [STRING] | any valid ease name
**style** | [STRING] | "light", "dark", "ocean", "forest", "fluoGreen", "fluoMagenta", "fluoYellow"
**exitFx** | [STRING]| "fadeOut", "slideUp", "slideDown", "slideLeft", "slideRight"
**exitTime** | [INT] | any number
**delayBefore** | [INT] | any number
**delayAfter** | [INT] | *not supported in this animation*