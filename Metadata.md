If you enable the `--output-metadata` option when using the `spew` command, Extract adds all the metadata fields extracted by Tika from each file parsed.

When outputting to Solr, a few extra fields are added that making working with the index easier. These are as follows.

 - `id`: a unique ID for the document, calculated by hashing the path.
 - `base_type`: the `Content-Type` without any parameters. Useful for file type based faceting.
 - `path`: the original file path.
 - `parent_path`: the file's parent path. Useful for drill-down faceting when combined with Solr's `PathHierarchyTokenizerFactory`. While faceting on the `path` field is technically possible, it's not desirable because you'll always get a facet for the file itself, with a document count of one.

When outputting to Solr, all metadata field names are converted to lowercase and non-alphanumeric characters are converted to underscores.

## Example Solr Schema

The following is an example of how to define the metadata fields in your schema, using path tokenisation on the `parent_path` and `path` fields. You will then be able to use drill-down faceting on the `parent_path` field in a client UI to navigate a hierarchy and view results per-directory.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<schema name="test" version="1.5">
	<types>
		<fieldtype name="string"  class="solr.StrField" sortMissingLast="true" omitNorms="true" />
		<fieldType name="long" class="solr.TrieLongField" precisionStep="0" positionIncrementGap="0" />

		<fieldType name="text" class="solr.TextField">
			<analyzer>
				<tokenizer class="solr.StandardTokenizerFactory" />
				<filter class="solr.StandardFilterFactory" />
				<filter class="solr.LowerCaseFilterFactory" />
				<filter class="solr.StopFilterFactory" />
				<filter class="solr.PorterStemFilterFactory" />
			</analyzer>
		</fieldType>

		<fieldType name="descendant_path" class="solr.TextField">
			<analyzer type="index">
				<tokenizer class="solr.PathHierarchyTokenizerFactory" delimiter="/" />
			</analyzer>
			<analyzer type="query">
				<tokenizer class="solr.KeywordTokenizerFactory" />
			</analyzer>
		</fieldType>
	</types>

	<fields>
		<field name="_version_" type="long" indexed="true" stored="true" />
		<field name="id" type="string" indexed="true" stored="true" multiValued="false" required="true" />
		<field name="base_type" type="string" indexed="true" stored="true" />
		<field name="path" type="descendant_path" indexed="true" stored="true" />
		<field name="parent_path" type="descendant_path" indexed="true" stored="true" />
		<field name="text" type="text" indexed="true" stored="false" />

		<!-- Main body of document. NOTE: This field is not indexed by default, since it is also copied to "text" using copyField below. This is to save space. Use this field for returning and highlighting document content. Use the "text" field to search the content. -->
		<field name="content" type="text" indexed="false" stored="true" />

		<!-- Dynamic fields for arbitrary metadata. -->
		<dynamicField name="metadata_*" type="string" indexed="true"  stored="true" />
	</fields>

	<defaultSearchField>text</defaultSearchField>

	<!-- Field to use to determine and enforce document uniqueness. -->
	<uniqueKey>id</uniqueKey>

	<!-- Text field to search by default. -->
	<copyField source="content" dest="text" />
</schema>
```