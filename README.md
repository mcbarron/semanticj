# semanticj

semanticj is a small browser JavaScript library for slicing and summarizing collections of records. It was built to drive dashboards and reports: load a set of records, filter them by attribute values, break them into groups, and compute simple statistics for each group.

The library calls each record an **Individual** and a collection of records a **Population**, following ontology terms. Attribute names can carry a namespace prefix, such as `citizens:hasStatus`, and you can look them up by the short suffix alone (`:hasStatus`).

This is version 0.5, a complete rewrite of the earlier 0.2 library (kept in `archive/`).

## What it provides

- **`Population`** holds a set of individuals. It can filter them (`filter`), group them by an attribute (`breakdownBy`), and compute `getSum`, `getAverage`, `getMedian`, `getMin`, and `getMax` for a numeric attribute. It also tracks which values each attribute takes across the population.
- **`Individual`** is a single record with an attribute lookup that accepts either a full attribute name or a `:suffix`.
- **`Filters`** is a set of attribute/value conditions. Values for the same attribute are OR'd, and different attributes are AND'd.
- **`BreakdownBy`** is the result of `breakdownBy`: one sub-population per distinct value of an attribute.
- **`$.fn.ontology`** is a jQuery plugin that binds a population to a page element. It loads data over AJAX, keeps the current filters, and calls your callbacks when the filtered population changes.
- **Formatting helpers** (`addCommas`, `roundNumber`, `getNumberFormatted`) format values as numbers, percentages, or dollar amounts.

## Example

```js
var people = new Population([
  { name: "Ann", team: "Red",  score: "10" },
  { name: "Bob", team: "Blue", score: "7" },
  { name: "Cy",  team: "Red",  score: "4" }
]);

people.filter("team", "Red").getSize();  // 2
people.getAverage("score");              // 7
people.breakdownBy("team").getPopSizes(); // { Red: 2, Blue: 1 }
```

With the jQuery plugin:

```js
$("#report").ontology({
  onpopulationChangeCallback: function (filteredPopulation, options) {
    // redraw charts or tables here
  }
});
$("#report").ontology("load", "data/records.json"); // JSON text with an "individuals" collection
$("#report").ontology("addFilter", ":hasStatus", "Open", true);
```

## Using it

Include jQuery, then `build/semanticj.js` (or `build/semanticj.min.js`) on your page. The library defines global classes and has no other runtime dependencies.

## Building

The build joins everything in `src/` into `build/semanticj.js` and minifies it to `build/semanticj.min.js`.

```sh
npm install
npm install -g grunt-cli   # if you don't already have the grunt command
grunt                      # build
grunt jshint               # lint
```

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
