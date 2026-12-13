# Mouse speed and Windows pointer settings

Bindings that move the mouse pointer (a stick aiming in a mouse game, a trackball or spinner sent as mouse
movement) send relative moves, like a real mouse. **Windows scales those moves with its own pointer settings**
(*Mouse Properties → Pointer Options*), so the same profile can feel faster or slower on another PC.

For such a binding, the binding details show a **Mouse speed** box:

![Mouse speed box in the binding details](https://raw.githubusercontent.com/wiki/QROACHATHOME/UCR-Next/images/mouse-speed.png)

| Line | Meaning |
|---|---|
| **Full stick ≈ … pixels per second · half ≈ …** | Roughly how fast the pointer moves on screen, including the binding's curve and Windows' pointer speed. Use it to compare setups. |
| **Windows pointer speed: 7 of 20 (moves ×0.625)** | The slider in Windows. The middle (10) leaves moves unchanged; lower slows them (down to 1/32), higher speeds them up (up to 3.5×). |
| **Enhance pointer precision: on/off** | Windows' mouse acceleration. When on, fast movements go further than slow ones, so the speed shown is only a guide. |
| **Ignore Windows pointer speed** | Cancels out the slider for every binding that moves the mouse, so a profile feels the same on any PC. Also under *Settings*. |
| **Open Windows mouse settings** | Goes straight to the Pointer Options tab. |

Acceleration can't be cancelled out from UCR-Next. For exactly the same speed everywhere, turn off *Enhance
pointer precision* in Windows and tick *Ignore Windows pointer speed*.

To change how fast a stick moves the pointer, change the binding's [response curve](Bindings-and-response-curves)
or sensitivity; the speed shown updates as you drag.
