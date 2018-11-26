### Memory model

QuestDB _cairo_ storage engine stores tables of data as files in a directory. Each table is stored in directory named after table. Each table column is stored as file in table directory, named after column. Optionally table can be partitioned on timestamp, by DAY, _MONTH_ or _YEAR_. In this case column files will be stored in sub-directories, named after specific time period.

Tables are appended to and data is never overwritten. Removing data is possible via either removing data partitions, which is in effect is removing directories on disk, or via copying subset of data into another table and dropping original table. To support "update" and "delete" use cases SQL is enhanced with dialect to identify versioned entities and query their history. _Delete_ is an append of new version with deleted flag. _Update_ is just an append of new version. The task is on SQL to sift through these updates in meaningful manner.

