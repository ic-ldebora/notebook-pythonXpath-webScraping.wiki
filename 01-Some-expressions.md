Returns the first `h1` node nested in some node `span` that is nested in some `div` node, which has its `class` attribute equal to `title`.
```
//div/span//h1[@class="title"][1]
```

Returns the text contained in the `a` node nested in a `h1` node.
```
$x('//h1/a/text()').map(e => e.wholeText);
```

Returns the parent of all `span` nodes.
```
$x('//span/..');
```

Returns all the `span` nodes (same as just `//span`).
```
$x('//span/.');
```

Returns the `class` attribute of all `span` nodes.
```
$x('//span/@class');
```
