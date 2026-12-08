# Draw Desk

One window for a construction-loan draw. Six systems (borrower portal, inspection portal, loan data, payment data, insurance, bank) feed a draw calculator, and every figure in the generated email or loan note visibly travels from the system it came from.

It runs as a late-90s style PC floating in the void of the internet. The six systems sit outside the screen, cabled in with dotted right-angle wires to the Draw Desk window on the desktop. Drag windows by their title bars and the wires re-route. Generated emails and notes pop up in their own window, and the dots swell and glow as each figure moves along a wire. Below 1150px wide the systems sit above and below the screen and the windows stack.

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
