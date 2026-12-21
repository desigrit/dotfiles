# UX color patterns

When a screen has one primary action, consider a two-color base and a single accent that fits the product. Use the base colors across most of the screen and apply the accent sparingly so the primary button draws the eye.

| Base color | Companion color | Accent for the primary action |
| --- | --- | --- |
| Brown `#3B2418` | Cream `#F2E8DA` | Baby blue `#8EC5FF` |
| Sage `#9CAF88` | Off-white `#F7F5EF` | Tomato red `#E8412C` |
| Gray `#2B2D31` | Silver `#D9DADC` | Yellow `#FFC93C` |

Use the squint test. Squint at the screen or blur a screenshot until the text is unreadable. The primary button should still be easy to spot. If another element draws the eye first, reduce its emphasis and check again.

# UX motion and touch feedback

For interactive interfaces, follow the feel of HQ on the companion display. Make each action feel responsive, precise and easy to follow. Keep the primary action clear during motion.

- Acknowledge taps, clicks and keyboard activation immediately. Start the action without waiting for the animation. Keep the hit target, focus and surrounding layout fixed while the visual moves.
- Give buttons a light centered bounce. HQ uses 330 ms, compresses by up to 6.5% at 19% of the duration, rebounds by 39% of that compression at 54%, settles by 9% at 79%, then returns to its original size. Cap the change in the longest dimension at 12 px so wide controls stay subtle.
- Use a brief Lottie ripple at the point of contact, centered for keyboard input. A switch can slide in 185 ms with a small bounce and a colored glow. Let sliders and drags follow the finger continuously. Use feedback once per gesture.
- Bring changing content into place with about 12 px of travel over 265 ms and a 200 ms fade. Keep transitions interruptible. Animate a change of view once, and keep labels and numbers steady during routine data refreshes.
- Use purposeful Lottie animations for actions and live states. Play effects once and reserve loops for active states such as listening or playback. Stop them as soon as the state ends or the control leaves the screen.
- Respect reduced motion and the product's animation setting. Keep the same functionality and clear static state cues when motion is off. Check fast repeated taps, interrupted transitions, touch and keyboard input.

## HQ design reference

- Reuse the native helpers in `src/HQ/Motion.cs` and the original 60 fps Lottie assets in `src/HQ/Motion/`. Touch is the tap ripple, SwitchGlow confirms a light change, Daylight moves the dimmer sun, SystemMeter animates the monitor icon and Voice shows active listening or playback.
- Keep standard card titles and icons aligned at all widths. Use 22 px semibold titles, 22 px icons, an 8 px gap and a 24 px left inset. Keep the Live captions action prominent. Associate each meter directly with its value and graph, using line styles as well as color.
