If you enable the metadata option when using the `spew` command, Extract adds a few of its own fields that we think are very useful.

 - `Content-Base-Type`: the `Content-Type` without any parameters. Useful for file type based faceting.
 - `Parent-Path`: the file's parent path. Useful for drill-down faceting when combined with Solr's `PathHierarchyTokenizerFactory`.

When outputting to Solr, all metadata field names are converted to lowercase and non-alphanumeric characters are converted to underscores.