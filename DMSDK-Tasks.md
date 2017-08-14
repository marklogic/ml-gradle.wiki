Version 3.0.0 features several new tasks for leveraging the new [Data Movement SDK](http://docs.marklogic.com/guide/java/data-movement) in version 4 of the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java).

## The problem 

The goal of these new tasks is to solve a common problem - you need to perform some kind of update operation on tens of thousands (perhaps even just thousands) of documents or more, and the operation times out in qconsole. So you then either break the operation up and run it multiple times in qconsole, or you write a new [CoRB](https://github.com/marklogic-community/corb2) job for an ad hoc operation that you may never perform again. It'd be much simpler if you could simply run a single command without having to create/deploy new modules or run the same thing over and over again in qconsole.

## The solution

ml-gradle now provides a better solution to this common problem by using DMSDK to perform all the updates, thus scaling to any number of documents, and with a very simple command line interface. The tasks in 3.0.0 are focused on common update operations on document collections and permissions, along with using collections and URI patterns to select the documents to update. But there's also support for easily creating your own tasks that use DMSDK to perform any kind of update based on any set of documents.

## Trying it out

To see all the new tasks, just run the following:

    gradle tasks

And look for the new "Data Movement Tasks" group.  

Here are a few examples to give you an idea of how the tasks work.

Let's say we have 1 million documents in a collection named "red". We can easily add those to another collection - note how "sourceCollections" defines the set of documents we want to modify, and "collections" defines the collections we want to add to each selected document:

    gradle mlAddCollections -Pcollections=blue -PsourceCollections=red

We can also explicitly set all the collections too:

    gradle mlSetCollections -Pcollections=red,blue,green -PsourceCollections=red

And then remove collections to get back to our original state:

    gradle mlRemoveCollections -Pcollections=blue,green -PsourceCollections=red

We can also select documents via a URI pattern (which is processed under the hood by [cts:uri-match](https://docs.marklogic.com/cts:uri-match):

    gradle mlAddCollections -Pcollections=xmlDocuments -PuriPattern=**.xml

