# Design Anti-Slop Rules

Applies to every design skill, the Senior UI/UX Engineer agent, and any UI
Claude produces. Source of the tells:
https://github.com/JCarterJohnson/vibecoded-design-tells

The core complaint about AI-built UI is that "they all look the same". The
fix is not a different default; it is a deliberate choice made for this
product, its users, and its brand.

## Known tells (avoid unless the product genuinely calls for it)
1. Stock shadcn/Tailwind defaults left unstyled (default radius, gray
   scale, shadows, spacing, component look).
2. "AI purple" / indigo-to-violet gradients.
3. Gradient-filled headline text.
4. Unprompted neon glow, glowing borders, glowing buttons.
5. Emoji used as icons.
6. Centered hero + three feature cards landing layout.
7. The cream background + serif headline + sage accent "tasteful default".
8. Bento grids used as decoration rather than to fit real content.
9. Glassmorphism / frosted translucent panels.
10. Aurora or soft multicolor background gradients.

Swapping one tell for another (purple -> cream/sage) is still a tell.

## Do instead
- **Derive from context:** start from the repo's existing design system,
  brand assets, and the product's domain and audience. Write down the
  intended feel in one sentence before designing.
- **Let content drive layout:** design with real data and copy; pick the
  layout that the content needs, not a template.
- **Restrained, purposeful color:** a defined palette as tokens; accent
  color used for meaning (primary action, state), not decoration.
- **Typography as hierarchy:** a deliberate type scale and weights do most
  of the work; avoid effects on text.
- **Real icons:** one consistent icon set, sized and aligned to the type.
- **Customize the component library:** if using shadcn/Tailwind or similar,
  set tokens (radius, color, spacing, shadow, font) so it does not look stock.
- **Every effect earns its place:** shadows, motion, blur, and gradients only
  when they communicate depth, state, or focus.

## Self-check before shipping UI
- Would someone guess this was AI-generated in 3 seconds? If yes, revise.
- Can each visual choice be justified by the product, not by habit?
- Are empty, loading, and error states designed, not defaulted?
- Does it meet accessibility basics (contrast, focus, keyboard, labels)?
