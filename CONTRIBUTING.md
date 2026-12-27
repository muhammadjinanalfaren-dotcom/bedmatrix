# Contributing to BedMatrix

Thanks for taking an interest in BedMatrix. Changes should make the planner more accurate, understandable, accessible, or reliable—not simply add complexity.

## Before changing the checker

1. Identify the user-facing problem the change solves.
2. Check whether the behavior is already covered by the Pairing Ledger or Model Limits.
3. For horticultural claims, use a relevant university or cooperative-extension source.
4. Preserve uncertainty where evidence is mixed or context-dependent.

## Implementation principles

- Keep the standalone app usable from GitHub Pages.
- Avoid adding a build system or dependency unless it provides a clear benefit.
- Preserve the 2D fallback if changing the Three.js renderer.
- Keep touch interaction, keyboard access, and narrow-screen layouts in mind.
- Do not describe approximate shade or root-depth models as precise simulations.
- Update README and the relevant documentation when behavior changes.

## Pull request checklist

- [ ] Explain the problem and the proposed change.
- [ ] Include sources for new gardening rules.
- [ ] Test the affected planner behavior.
- [ ] Check 2D and 3D modes if rendering is affected.
- [ ] Check a phone-sized viewport if layout or interaction is affected.
- [ ] Update documentation and screenshots when they become inaccurate.

## Scope

Small, focused changes are preferred. Avoid unrelated redesigns, speculative features, and unsupported gardening claims.
