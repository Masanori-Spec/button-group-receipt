# ButtonGroupReceipt

[配布ZIPをダウンロード](./ButtonGroupReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for Java Swing ButtonGroup and the three distinct things that can look like "selected": the group selection model identity, each button's selected bit, and membership. A refactor replacing clearSelection with setSelected(false) can leave a selected option active. A selection event can observe the new group pointer before its selected bit is set. Removing a selected button can clear the pointer without clearing that button's bit. This tool compares those effects on a finite synthetic timeline and selects the smallest permitted edit preserving the observations you specify, or HOLD.

## Example and use

Requirements: Python 3 standard library and Linux OpenJDK 21.0.13.1 (source-file launcher, headless). No installation, network, real UI, application-project access, or user data.

From the extracted root (fresh output paths):

    python3 -B button_group.py plan examples/01-deselect-selected-vs-clear.json --out receipt.json --export replay
    python3 -B button_group.py check examples/01-deselect-selected-vs-clear.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Without --out, the receipt goes to stdout. Example 01 starts with button 0 selected and buttons 0/1 in the group. Old clearSelection clears both pointer and bit, and emits one model change then one deselection item event. A candidate button.setSelected(false) is not equivalent: it leaves both pointer and bit set. Even group.setSelected(model,false) leaves the selection alone in this measured version. The planner considers admitted alternatives and finds the minimal choice satisfying the specified observations.

The export holds exact source (Java probe and Python bridge), recipe, full trace, named observations, canonical final native core bytes and evidence JSON; replay runs real Swing, then verifies its trace against the model. This is not a code generator for an arbitrary UI.

## Fixture and operations

Exactly three fixed JToggleButton objects with their original JToggleButton.ToggleButtonModel on one ButtonGroup. IDs 0,1,2 denote stable reference identity for one epoch. Fixture selected and enabled are three-element boolean arrays; members is an ordered list of 0..3 distinct IDs. Initial add order determines which already-selected member wins. Initial setup isn't logged. Unlisted buttons retain their independent toggle state. All steps run on Swing EDT with no display peer, actual mouse/keyboard input, UI rendering, model replacement, callbacks or additional groups.

A contract has 1..8 steps, at most 4 fixtures, 1..5 distinct choices per step, 1..60 named views. Each step contains old and choices; target old/candidate/soft preserves the corresponding old or candidate-first-choice observation or only affects the secondary score. Stage 0 is initial setup. The exact metric names are shown in named examples and evidence.

Allowed operations and integer args:
- noop, reset, clear: no args. Reset replaces all three synthetic objects/group and increments epoch; cumulative event count is retained. clear invokes ButtonGroup.clearSelection.
- add, remove: one ID; call the raw group API, including repeat add or an unlisted remove to diagnose misuse. Repeated add may duplicate the enumerated list; a remove may detach the model even if another list entry remains.
- add_unique: one ID; guard already-listed IDs, otherwise add. remove_member: guard an unlisted ID, otherwise remove. They do not repair preexisting stale state.
- button_select, model_select, group_select: ID, 0/1 boolean code; call respective setSelected API. Raw group_select can target an unlisted model for diagnosis; it is not recommended as a membership management operation.
- group_member_select: same args; guard unless the ID is listed exactly once and its model is linked to the group. The guard intentionally does not invent clearing behavior for false.
- enabled: ID, 0/1; native button.setEnabled.
- click: ID; programmatic doClick(0), without actual input or display.

IDs outside 0..2 and invalid args fail schema validation. A guard is a modeled no-op observation, not an unsupported-native HOLD. The selection planner compares hard metrics and returns a bounded proof only for the supplied synthetic scenarios.

## Reading the receipt

- group_state = [member tape, selected model identity (-1 for none), 3 x button flags]. Flags in order: selected, model-enabled, armed, pressed, model linked to this group, component-enabled.
- group_selected records identity queries group.isSelected(model) for all three buttons, not copies of the selected bits. members preserves actual enumeration order and duplicates; selected_member_ids uses distinct listed identities. detached_listed_ids and duplicate_ids report raw misuse. selection_pointer_agrees iff the selected listed ID set equals the pointer singleton (or both empty). membership_agrees iff unique listed identity set equals linked model set. consistent_group requires both. Independent unlisted selections are valid and excluded from member exclusivity.
- A raw group selection of an unlisted model can set a foreign pointer on the measured version. Adding that preselected outsider afterwards can deselect its bit while leaving the pointer. Reissuing the same group selection can be a no-op; a subsequent linked model call can resolve the bit based on the pointer, even with false. These are pinned-runtime misuse observations, not claims of supported Swing design or behavior on another implementation.
- remove selected member clears the pointer without deselecting the bit; no model item/change event occurs for raw removal. Repeat add of an existing button may leave duplicate list entries; removing one instance detaches the model and can leave a selected listed identity not controlled by the group. clearSelection clears the pointed model, not every detached selected list entry. Recommended guarded alternatives reject specific membership misuse but do not infer intent or guarantee repair of already-inconsistent state.
- A new valid selection sets the group pointer first, deselects the old model (change then item), then selects the new model (change then item). events includes type, source ID and full group state at synchronous model-level notification, so transient_pointer_disagrees can be positive even when final consistent_group is true. transient_multiple_selected_members also records intermediate states. No callback modifies application state. Event order is a tested observation of the runtime, not a general guarantee from the API documentation.
- doClick(0) on an enabled toggle also emits change events for armed/pressed and a model action. Clicking the already-selected grouped button can produce action without item changes. Disabled click performs no state change or events in the observed setup; direct programmatic selection of a disabled button is still possible. Setting enabled does not clear selection. The receipt distinguishes requested flag, identity pointer, selected bits and event order.
- events_change, events_item, events_action and event_total count actual synchronous model notifications; epoch distinguishes resets. guard_retained confirms no changes when wrapper rejects a call.

## Primary references and distinction

- [Oracle ButtonGroup, Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/ButtonGroup.html)
- [Oracle JToggleButton.ToggleButtonModel, Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/JToggleButton.ToggleButtonModel.html)
- [Oracle ButtonModel, Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/ButtonModel.html)
- [Oracle AbstractButton, Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/AbstractButton.html)

Those APIs perform button actions; ButtonGroupReceipt adds explicit multifixture trace preservation, event snapshot comparison and minimum allowed changes. No new selection algorithm is claimed. RadioStateBerth addresses PDF /V and /AS appearance synchronization, not Swing models. ListSelectionReceipt addresses list row-index selection, not button identity/pointer membership. General GUI events, display, look-and-feel/focus, accessibility, reentrant listeners, model replacement, cross-group membership, arbitrary source code, parallel operations, platform/runtime compatibility, real application correctness, and user intention inference are out of scope.

Planner ranks changed sites, number of changed observations versus the candidate program, then choice indices. It proves all possibilities at the first feasible edit depth before selecting. Cap defaults to 10,000 (range 1..10,000). Unknown runtime or native mismatch, cap exhaustion, infeasibility or bad reference => HOLD, exit 3 and no export. Input/schema or receipt alteration => exit 2. The runtime gate checks Linux and reported exact Java version; measured build and tests appear in VALIDATION.md. MIT with all inherited contributor notices.
