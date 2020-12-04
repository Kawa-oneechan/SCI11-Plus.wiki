Since a `View` object's `scaleSignal` is a full 16-bit value but only two bits are used: `VM_SCALABLE` and `VM_AUTO_SCALE`. I claimed the rest for my own use, to enable recoloring effects.

* Setting the *high* byte of `scaleSignal` to 1 makes the View render as an all-black silhouette.
* Setting it to 2 makes the View render according to the color remap table. In other words, usually darkened.
* Setting it to 3 makes the View render as a silhouette of color #253, and thus in turn be remapped. This could do good dynamic shadows.

Setting 2 may look something like this:
```clojure
; In a View class or instance:
(method (doit)
	(super doit: &rest)
	(if (== (self onControl: true) ctlGREY)
		(self scaleSignal: (| (self scaleSignal?) $200))
	else
		(self scaleSignal: (& (self scaleSignal?) (~ $200)))
	)
)

; Earlier
(RemapColors rcPERCENT 253 64)
```
![](https://raw.githubusercontent.com/Kawa-oneechan/SCI11-Plus/master/.assets/colorhaxdemo1.gif)