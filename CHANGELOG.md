# Changelog

Versions follow a documentation contract rather than an API: the patch number moves for a
fix that changes no documented behaviour, the minor number for a new capability an activity
could be written against, and the major number when an existing activity's instructions would
have to change.

The version is a single `VERSION` constant in `index.html`, shown beside the wordmark and in
full under About. `BUILD` carries the build date. Please quote both in any bug report.

## 1.1.0 — 2026-12-01

Measurement tools on the expanded plot, asked for by students after the first class session:
they wanted to change the graph scale to judge slopes, and to get a rate of change at a point.

- **Secant.** Two pinned points draw a line between them and report the change in each variable
  and the average rate. Three or more measure each consecutive pair, so narrowing the gap shows
  the average rate converging on the instantaneous one.
- **Tangent.** Double-click the curve for the instantaneous rate at that point; double-click
  again to clear it.
- **Area.** A Measure row offers Secant, Area or Both. Area shades between the outermost pins
  and integrates by trapezoid.
- **Axis-aware units.** Against Time a slope is a rate and the integral of a rate variable is a
  physical total. Against any other variable — which the *Reading the graphs* module has
  students do on purpose — the same measurement is a ratio in mixed units, is never called a
  rate, and Area is unavailable with a note saying why. The integral of a level or concentration
  is labelled an area under the curve rather than a total.
- **Orientation.** Two steps and a closing paragraph added to *Reading the graphs*, so the tools
  are introduced in the app. The steps have students measure the average rate across the first
  twelve hours of a fast (−1.16 mg/dL per h) and then the instantaneous rate just after it
  begins (−32.0 mg/dL per h), which is the same point rule I makes about describing a curve by
  its endpoints.

Both the secant and the tangent are measured from the recorded curve, not read out of the model,
which stores no net rate for any level variable. Measuring them the same way is what makes them
converge.

No change to the physiological engine. The healthy 24-hour fast is unchanged at 80.0 and
79.8 mg/dL with metabolic rate flat at 75.0 kcal/h.

## 1.0.1 — 2026-11-07

Two fixes, both on the **Defaults** button, both found by undergraduate teaching assistants
reviewing the first lab activity.

- **Defaults re-rendered stale values.** The handler redrew the previous derived state without
  recomputing it, so after *Reset → Defaults* the control slider read 100% while every
  measurement, the hormone panel and the diagram still showed the previous experiment's
  numbers until the clock next moved. It now recomputes first, matching what Reset already did.
- **Defaults cured the patient.** Both patient modules carry their pathology in the scenario's
  controls, and Defaults reset to the healthy baseline with no guard, so pressing it mid-case
  restored insulin secretion while the body stayed hyperglycaemic. Defaults now restores the
  active module's own starting controls; outside a module the behaviour is unchanged.

No change to the physiological engine. The healthy 24-hour fast is unchanged at 80.0 and
79.8 mg/dL with metabolic rate flat at 75.0 kcal/h.

## 1.0.0 — 2026-11-05

First use with a class. This build's own About line reads `v0.9.1`; the number was raised to
1.0.0 only after the session, so there is no separate 1.0.0 artifact.

## 0.9.1 — 2026-10-31

The first versioned build, and the first to carry a version number at all. Everything here
came from teaching-assistant and supervisor review of the pre-lab.

- Arrow stroke weight roughly doubled at the low end, so a slow flow is still visible.
- A persistent banner at the level bar carrying each level's name, what is new at that level,
  and why it matters. Previously this text appeared only in a dialog on manual level changes,
  which meant it never appeared at all for the task-driven changes the pre-lab uses.
- A split contrast standard: AAA for grey information text, AA with headroom for the
  colour-coded diagram labels. An earlier attempt at AAA everywhere darkened the whole diagram
  and was reverted.
- The diagram stretched vertically, viewBox 1560 × 700 → 1560 × 854, to relieve crowding.

Note that **two different builds carry the `v0.9.1` tag**, before and after the vertical
stretch, because the stretch shipped after the release announcement had already gone out under
that number. For anything from before 2026-11-05, `BUILD` distinguishes them and `VERSION`
does not.

## Before 0.9.1

Developed without version numbers, from the first prototype through the pre-lab and lab
review rounds. The per-round record of what changed and why lives outside this repository, in
the project's review log.
