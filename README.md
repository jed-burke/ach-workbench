# ACH Workbench

A single-file, browser-based tool for **Analysis of Competing Hypotheses** (ACH), the structured analytic technique developed by Richards J. Heuer Jr. Score each piece of evidence against every hypothesis; the hypothesis with the least weighted inconsistency survives.

**Try it:** https://jed-burke.github.io/ach-workbench/

No install, no build step, no server. Use the link above, or download `index.html` and open it in a browser.

## What it does

- **Live ranking.** Hypotheses are ranked by weighted inconsistency as you score. Lower survives.
- **Consistency adds nothing.** Following Heuer, evidence that fits a hypothesis does not raise it; only inconsistency counts against it.
- **Credibility weighting.** Each row is rated High, Medium or Low, which scales its penalties.
- **Diagnostic tags.** A row is *diagnostic* if it scores differently across hypotheses, and *non-diagnostic* if it does not, so you can see which evidence actually separates them.
- **Linchpin detection.** A row is a *linchpin* if removing it changes the leading hypothesis or the rank order. These are the rows to verify first.
- **Sensitivity by hand.** Untick a row to drop it from the scoring and watch what your conclusion rests on.
- **Undo, import and export.** Copy the matrix as CSV for a spreadsheet or slide, or as JSON to restore it later.

## Scoring

| Cell | Meaning | Penalty |
|---|---|---|
| C | Consistent | 0 |
| N | Neutral or not applicable | 0 |
| W | Weak tension | 0.5 |
| I | Inconsistent | 1 |

Each penalty is multiplied by the row's credibility: High 1, Medium 0.7, Low 0.4. A hypothesis's score is the sum over included rows.

Click a cell to cycle C → N → W → I, or focus it and press C, N, W or I.

## Import format

**CSV:** the first column is the evidence label, then one column per hypothesis with cells C, N, W or I. Optional columns named `Credibility` (H/M/L), `Included` (yes/no) and `Note` are recognized by their headers.

```csv
Observation,Credibility,H1 Disk full,H2 Expired password,Note
A. Job fails at the sign-in step,H,I,C,Application log
```

**JSON:** paste or load the output of *Copy JSON* to restore a matrix exactly.

## Your data

The matrix is saved only in your browser's local storage on your device. Nothing is sent anywhere; the only network request is for the Manrope web font, and the page falls back to a system font without it. Clearing your browser's site data erases the matrix, so use *Copy JSON* to keep a copy.

## Example

The built-in example is a fictional case (a nightly backup that fails three nights running) with four hypotheses and nine rows. It shows credibility weighting, a non-diagnostic row and two linchpins. Use *Blank matrix* to start your own.

## Limits

- The score measures inconsistency, not probability. It structures judgment; it does not replace it.
- Rows are treated as independent. If two rows come from the same source or the same underlying observation, merge them or lower their credibility so the matrix does not count one fact twice.
- The result is only as good as the hypothesis set. Keep a hypothesis you consider unlikely in the matrix until the evidence rules it out.

## Reference

Richards J. Heuer Jr., *Psychology of Intelligence Analysis* (Center for the Study of Intelligence, 1999), chapter 8, "Analysis of Competing Hypotheses."

## License

MIT. See [LICENSE](LICENSE).
