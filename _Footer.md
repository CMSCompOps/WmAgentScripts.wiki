# Introduction
There are three layers of mongoBD storage structure: dataSize, storageSize, and fileSize.
1. The dataSize metric is the sum of the sizes (in bytes) of all the documents and padding stored in the database.
2. The storageSize metric is equal to the size (in bytes) of all the data extents in the database. This number is larger than dataSize because it includes yet-unused space (in data extents) and space vacated by deleted or moved documents within extents.
3. The fileSize metric is equal to the size (in bytes) of all the data extents, index extents and yet-unused space (in data files) in the database. This metric represents the storage footprint of your database on disk.** This is the size of all the data files.**

# Compact the database
blublu


