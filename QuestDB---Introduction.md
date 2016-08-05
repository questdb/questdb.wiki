QuestDB is a time series database written entirely in Java. It stores data in columns on disk as memory mapped files. Single data object is called "journal". We use this term to describe something that is table of data in chronological order. QuestDB can have unlimited number of journals and each journal can have unlimited amount of data.

Journals are directories on disk. Journals can be optionally partitioned by time, in which case they will have sub-directories, one for each time interval. Journals are accessed using single writer/ multiple reader model. Data in journals is appended to and never overwritten.

Journals can be accessed either from Java using QuestDB as library, via REST API or Web Console using QuestDB as a standalone server. Data append is either programmatic from Java or via delimited file upload via REST.

To query Journals QuestDB supports largely standard SQL language. As it is the case with append, SQL can be executed programmatically via Java API, REST API or interactively via Web Console. QuestDB SQL dialect is quite extensive. It supports regular filtering, filtering by regular expressions, unlimited subqueries, unlimited joins, subqueries and analytic functions. SQL time series extensions include interval search that uses partition pruning, data resampling and "as of" time series join.

For embedded applications QuestDB SQL implementation provides compiled queries with parameters.