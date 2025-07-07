Welcome to the build123dWebAssmGenDemo wiki!
from chatgpt:

As a Model Designer (writing scripts):

    Better code ergonomics:

        Grouped Parameters: Ability to logically group parameters (e.g. “Dimensions”, “Appearance”, “Material”) for organization in the UI and scripting (p.dim.height or p['Appearance'].color).

        Parameter dependencies: Simple syntax for computed/default values (p.w = p.h * 2) and for enforcing relationships (p.area = p.h * p.w).

        Dynamic parameters: Add/remove Parameters at runtime (e.g. if advanced: p.add(Parameter(...))).

        Computed-only parameters: Define “read-only” computed values that appear in the viewer but can’t be edited (like area or volume).

        Meta parameters: Ability to specify descriptions, tooltips, units, categories, icons for each parameter.

        Minimal boilerplate for conditions: Express parameter visibility/enabledness declaratively instead of wiring up callbacks (visible_if= lambda p: p.w > 100).

        Multiple parameter sets: Switch between different presets/scenarios easily (p.apply_preset('draft')).

    Robust tooling support:

        Type safety/autocomplete: The editor fully understands Parameters (so p.height. offers min, max, value, etc.).

        Validation: Catch invalid parameter definitions before runtime.

        Docs in editor: Hovering over a parameter shows its description, units, and constraints.

    Reproducibility & portability:

        Parameter snapshotting: Save and reload a ParameterList as JSON to recreate the same model later.

        Minimal viewer coupling: Design Parameters in pure Python, test them in VSCode, and only later push to viewer.

    Advanced workflows:

        Event hooks: “Do something extra when this parameter changes” (on_change=lambda v: recalc_noise()).

        Undo/redo support: Enable viewer undo/redo of parameter changes.

👀 As a Model Viewer (UI for Parameters):

    Usability and clarity:

        Hierarchical display: Grouped Parameters can be collapsed/expanded in the UI.

        Input constraints: Sliders/text boxes enforce min/max/step with clear feedback (disable Apply button if invalid).

        Units conversion: Display/edit parameters in user’s preferred units (mm ↔ in, ° ↔ rad).

        Preview support: Optionally show changes live while dragging sliders or only after “Apply”.

        Reset to default: One-click reset per parameter or for the whole ParameterList.

        Parameter search/filter: Quickly find “width” or “color” in long lists.

    Flexibility:

        Custom widgets: Allow plugins for custom ParameterWidgets (e.g. color picker for “color” parameter).

        Dynamic visibility/enabledness: Parameters update immediately in UI when rules change (e.g. toggle radius field visibility).

        Import/export ParameterList: Save current parameter values as JSON and reload later.

        Presets: Apply preconfigured sets of parameters (“Draft Quality”, “Production Quality”).

    Responsiveness:

        Error handling: If an updated ParameterList causes model build errors, show meaningful feedback.

        Undo support: Let users revert parameter changes.

    Advanced UX:

        Multi-parameter adjust: Support adjusting multiple related Parameters together (e.g. uniform scale).

        History tracking: View or revert to previous ParameterList states.

        Scripting API: Power users can automate Parameter changes or batch-process models.

        Visualization helpers: Highlight parts of the model affected by a parameter in the viewer (hovering over width highlights edges that change when width is adjusted).