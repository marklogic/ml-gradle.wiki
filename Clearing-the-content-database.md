Call "gradle mlClearContentDatabase" (or usually "gradle mlclearcon") to delete all documents in your content database, or alternatively just a collection of documents.

To delete all documents, include the flag -PdeleteAll=true. This flag is required to decrease the chance that you run this task accidentally. 

To delete documents in one collection, include the flag -Pcollection=name, where "name" is the name of the collection you want to delete. This is often useful in conjunction with a Content Pump task that adds documents in a given collection - you can use this to wipe all those documents out. 

If you don't specify either flag, you'll get some instructions on how to use the task. 