# Do this

Could be in a new repo, could be on Runkit. Spend as close to zero time on UI as possible. (Note: `ava` doesn't run on Runkit, but we can just use a simple assertion library (e.g. `chai`) rather than a full test-runner)

* [ ]  create some simple sample data - few tens of rows max (ideally in a shared location like a gist, watch versioning though); **not** using the current `response` format (it's not very good!)
* [ ]  write text description of a few specific aggregations we've already done (e.g. 1 simple, 1 with denominator, 1 with a dependency)
* [ ]  write *tests* for each - not tied to any specific implementation
* [ ]  try a general codification of the description of each
* [ ]  pick one of the libraries below and describe the aggregation in their specific format 

## Libraries
* [ ]  `universe` (and its link to dc.js) - https://crossfilter.github.io/universe/
* [ ]  `reductio` for more advanced aggregations on `crossfilter` - https://github.com/crossfilter/reductio
* [ ]  one or more of the _transducer_ libraries (on `npm`: `transducers.js`/`transducer-js`/`transduce`/`transducist`)

## Now for something completely different
* [ ]  `frappe` (backend not charts) - https://frappe.io/docs/


