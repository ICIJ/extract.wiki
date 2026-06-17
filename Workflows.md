The two commands at the core of Extract are `queue` and `spew`. The former recursively scans a given path and queues all the files it finds (with pattern exceptions possible) in a distributed queue. The latter either pulls files from a distributed queue or scans a path in a separate thread, using its own internal queue, and spews out text and metadata.

> If you want a managed version of these workflows — with a UI, named-entity recognition and access control — use [Datashare](https://datashare.icij.org/), which drives the same engine through its `SCAN → INDEX → NLP` pipeline. See [[Extract and Datashare]]. The recipes below are for the standalone CLI.

## Backends at a glance

Extract's queue, report and output layers are pluggable:

 - **Queue** (`--queueType`, `-q`): `redis`, `mysql`, `amqp`, or an in-memory array (the default when no queue is given).
 - **Report** (`--reportType`, `-r`): `redis`, `mysql`, or an in-memory hash. The report records which files have already been processed so a job can be resumed.
 - **Output** (`--outputType`, `-o`): `file`, `stdout`, `solr`, or `rest`.

## Text Extraction

If you're only processing a few thousand files, then running a single instance of Extract without a distributed queue is sufficient:

```bash
extract spew -r redis -o file --outputDirectory /path/to/text /path/to/files
```

The `-r redis` parameter tells Extract to save the result of each file processed to Redis. This way, if you have to stop the process, you can resume where you left off — successfully processed files will be skipped.

You'll probably want to do something more useful with extracted text than save it to disk. You can get Extract to write to a Solr endpoint:

```bash
extract spew -r redis -o solr -s http://solr-1:8983/solr/my_core /path/to/files
```

When spewing is done, trigger a commit so the results show up in Solr:

```bash
extract commit -s http://solr-1:8983/solr/my_core
```

Or roll back the changes:

```bash
extract rollback -s http://solr-1:8983/solr/my_core
```

> **Note:** Solr was the index used for the original [Panama Papers](https://en.wikipedia.org/wiki/Panama_Papers) work and is still supported by the CLI, but ICIJ's current platform — [[Datashare|Extract and Datashare]] — indexes into Elasticsearch. If you're starting fresh and want a searchable index, prefer Datashare.

## Distributed Text Extraction

This is the workflow we use at ICIJ for processing millions of files in parallel. The `--queueName` parameter namespaces the job and avoids conflicts with unrelated jobs using the same Redis server.

First, queue the files from your directory. For best performance, run this directly on the machine that the volume containing the files is connected to, not over the network:

```bash
cd /mnt/my_files
extract queue --queueName job-1 --redisAddress redis-1:6379 ./ 2> queue.log
```

You'll be running Extract processes on many different machines, so you should export your file directory as an NFS or similar network share, then mount the share to the same path on each of your extraction-cluster machines.

With NFS, this would be done as follows (where `nfs-1` is the hostname of your file server):

```bash
sudo mkdir /mnt/my_files
sudo mount -t nfs4 -o ro,proto=tcp,port=2049 nfs-1:/my_files /mnt/my_files
```

You can then start processing the queue on each of your machines:

```bash
extract spew --queueName job-1 -q redis -o solr -s http://solr-1:8983/solr/my_core -r redis --redisAddress redis-1:6379 2> extract.log
```

In the last step, we instruct Extract to use the queue from Redis (`-q redis`), to output extracted text to Solr (`-o solr`) at the given address, and to report results to Redis (`-r redis`).

## Backing Up and Restoring a Queue or Report

It's possible to dump a queue or report to a backup file in case we need to restore either later on.

```bash
extract dump-queue --queueName suspicious-files --redisAddress redis-1:6379 queue.json
extract dump-report --reportName suspicious-files --redisAddress redis-1:6379 report.json
```

Restoring is simple:

```bash
extract load-queue --queueName suspicious-files --redisAddress redis-1:6379 queue.json
extract load-report --reportName suspicious-files --redisAddress redis-1:6379 report.json
```

You can also use I/O redirection if your command line environment supports it. For example, the above commands could be rewritten as:

```bash
extract dump-queue --queueName suspicious-files --redisAddress redis-1:6379 > queue.json
extract wipe-queue --queueName suspicious-files --redisAddress redis-1:6379
extract load-queue --queueName suspicious-files --redisAddress redis-1:6379 < queue.json
```

## Reindexing After Solr Schema Changes

You might have made a mistake in your original schema and now need to change the type of a field, or change the way it's tokenised. You can edit the schema and make as many changes as you like, but the original data would still be stored and indexed as specified in the old schema.

There are two ways to work around this: reindex all your files again, or use the `copy` command, which pulls the fields you specify from each document and adds them back to the same document, forcing reindexing.

A common example is when you change a string field to a `Trie` number field after indexing. Solr will then return an error message in place of these fields. To fix them automatically, run `copy` filtering on the bad field.

```bash
extract copy -f "my_numeric_field:* AND -my_numeric_field:[0 TO *]" -s ...
```

This causes the copy command to run only on those documents which have a non-number value in the number-type field.

Internally, Extract performs an [atomic update](https://solr.apache.org/guide/solr/latest/indexing-guide/partial-document-updates.html) of the specified fields only, without causing the other document fields to be lost.
