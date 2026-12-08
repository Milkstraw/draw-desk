# Draw Desk

One window for a construction-loan draw. Four systems (borrower portal, inspection portal, loan data, payment data) feed a draw calculator, and every figure in the generated email or loan note visibly travels from the system it came from.

It runs as a faux desktop: the systems sit on the left, wired into the Draw Desk program with dotted right-angle wires. Drag any window by its title bar and the wires re-route. Generated emails and notes pop up in their own window, and the dots swell and light up as each figure moves along a wire. Below 1100px wide the windows stack instead.

- **Generate email / Generate note** — writes the message one sourced figure at a time.
- **Pull data** — refills the calc from each system in turn.
- **Hover any figure** to trace it back to its source; **click a system** to see its raw response.
- **Manual / Draw Desk toggle** — plays the same draw done by hand and compares the times.

All data is synthetic. The APIs are mocked in the page. Manual step times are typical estimates, not measured runs.

## Run

It's a single static file. Open `index.html` in a browser, or serve the folder:

```
python -m http.server 5180
```

## Draw math

For each budget line: `approved = min(requested, max(0, inspected% × budget − prior funded))`. Net wire = approved − draw fee. Remaining holdback = budget − prior funded − approved.
