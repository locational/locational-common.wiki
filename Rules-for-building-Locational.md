
In the following list, `data` refers to larger, homogenous collections of similar objects, as distinct from _UI_state_

## Components, state and data

1. Do not observe `data` (and no `data` in `state`)
3. Views must observe at least 1 filter or control for the data
2. Process data outside the view



## Transducing data for display

Expect to receive a request for data, and be able to return a 

1. Requests for updated data are throttled/cached/combined or otherwise reduce number of recalculations
2. Lazy evaluate if you can


## Charts

> "Everything is a chart - except anything that cannot be."

1. Expect charts to have a unified interface for every chart type (incl. maps?)
2. Charts can take `addEventListeners` for clicks - all they do in response is to `emit` the event with the row/feature
3. Charts observe nothing, will be updated only when specifically called - e.g. in response to a change in an observed/subscribed re-calling a `calculateChartData` function (ideally don't observe any data themselves)


## DataThings

- Just data. Each cell is editable as 'real' values.
- Each column/field has a `type`, a default `display` format (can be overridden), a `value`(!)


## DataViewThings

- No 'real' data. Only computed values.
- Not necessarily the same shape as the input DataThing - can be a transformed version.
