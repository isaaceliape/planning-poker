# Design — Planning Poker

Scene: A team huddling in a meeting room, often in lower ambient light, glancing at a shared screen. Dark-first. Calm.

Color strategy: Restrained — tinted neutrals (slate/stone) + one muted teal accent for selection state. No saturated cards, no hero numbers. Cards use subtle elevation, not borders.

Theme: Dark first (physical scene forces it: dim meeting rooms, projector/screen viewing). Light toggle available, not default.

Typography: System sans-serif stack. Large, clear numerals on cards (the number IS the content — hierarchy through scale + weight). Labels small, muted.

Layout: Centered card grid. Cards size to content, not fixed equal cards. No nested cards. One container, not wrapped.

Cards: Each card is a flat rounded rectangle with a subtle inner shadow on hover, solid fill when selected, bright teal ring when selected. No gradient text. Numbers are solid white on dark slate.

Motion: No layout animations. Cards get a quick scale (0.96 → 1.0, ease-out-quart, 120ms) on click. Re-reveal resets with fade-in (200ms ease-out).

Copy discipline: No instructions on screen; cards are self-evident. No restated headings.
