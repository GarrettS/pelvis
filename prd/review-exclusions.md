# Review Exclusions

Decisions the maintainer has made about Codex review findings. Codex does not raise a finding listed here again within the entry's scope.

## Clone settle animation: older code in `scripts/sortable-list-form.js`

**Scope:** only the change on branch `settle-composite`. That change animates the drag clone home with `composite: 'add'`, wraps lines over 90 characters, and comments the two `throw` statements. Later changes to these functions get the full review.

**Decision:** do not make these changes to existing code in this change:

- Move the stateless callbacks in `replaceForms` and `playEntrance` to module-level functions.
- Reduce the `SortableListForm` constructor to three or fewer parameters.
- Set `name` and `aria-hidden` as properties instead of through `attrs`.
- Replace the form's `card` class with other selectors in `css/layout.css` and `css/diagnose.css`.
- Add a blank line after the guards in `#create` and the constructor.
- Rename `ol` in the constructor and `playEntrance`, and `dy` in `#settleClone`.
- Replace the `animationend` listener in `playEntrance` with one listener on the list.
- Show and hide the drop bar with a class instead of `--dropbar-opacity`.

**Reason:** the findings are small and concern code that was there before this change. The drop bar change might also alter behavior.

**Decision:** keep the template literal in the `#settleClone` keyframe, `translateY(${dy}px)`. Do not change it to string concatenation.

**Reason:** the maintainer finds the template literal easier to read here. The reorder animation in `#animateLayoutChange` writes the same value the same way.
