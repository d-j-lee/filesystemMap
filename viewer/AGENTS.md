# fsmap report viewer

Run `node --check viewer/app.js` and exercise reports with synthetic filenames.

## Code Review Rules

- Display paths, labels and Git metadata as text. Keep repository data out of HTML and executable attributes, including in search results and tooltips.
- Check selections and links after pruning or loading another snapshot. A retained ID must still point to the intended node in the displayed tree.
