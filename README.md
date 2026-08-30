## Datepicker UI
A static datepicker component built with only HTML and CSS — no JavaScript.

## What this is
	•	An input field styled with a dd / mm / yyyy placeholder
	•	A calendar toggle button with an inline SVG icon
	•	An absolutely positioned calendar popup showing a full month grid

This is a UI-only component. Clicking dates, navigating months, and opening/closing the popup are not wired up — that’s left for a future JavaScript pass.

## Files
	•	index.html — markup and embedded styles (single file, no external dependencies)

## Structure
	•	.field — wrapper, positioned relatively so the calendar can anchor to it
	•	.input-row — the input + toggle button
	•	.calendar — the popup, absolutely positioned below the input
	•	.calendar-grid — the day-of-week header and date table

## Customizing
Colors, fonts, and spacing are controlled by CSS custom properties at the top of the <style> block:
:root {
  --ink: #201f1c;
  --paper: #faf9f6;
  --accent: #2f6f62;
  --today: #c1543e;
}

Change these to restyle the whole component without touching the rest of the CSS.

## Next steps (if adding JavaScript later)
	•	Toggle .calendar visibility on button click
	•	Update .month-title and regenerate .calendar-grid rows on prev/next
	•	Add/remove .selected class on date click and sync the input value