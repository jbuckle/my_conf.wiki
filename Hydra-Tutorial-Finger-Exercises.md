## Introduction

While I do think that collaborative exercises will be more engaging than more reading + individual work, it is the case that there are some basics you should have before attempting the exercises that comprise the rest of this tutorial.  This page will present these as concisely as possible.  Do note that significant google-fu may be necessary to complete the tutorial even after reading this.  

## Hydra from 30,000 Feet

Described simply, Hydra is a framework for interacting with two backend services that have distinct but  overlapping areas of responsibility.  These two services are the [Fedora Repository](http://www.fedora-commons.org/) and [Apache Solr](http://lucene.apache.org/solr/).  Almost everything that the Hydra framework implements revolves around easing interaction from Rails with these components.    

### Fedora 

Essentially, Fedora is to a Hydra project what the relational database is to a more typical Rails application.  It handles creating and persisting domain objects.  In Hydra, Fedora is manipulated through the ActiveFedora library, which is patterned after ActiveRecord. 

Unlike a RDBMS, Fedora does not store data as rows in tables.  It is instead a graph based store, in which every Fedora 'object' (and we'll get into the guts of one later) is a vertex on a directed graph.  The edges of this graph are RDF triples specifying the relationships between objects.  For instance, one object could represent a TAPAS 'Collection' and all content objects related to that collection would assert that they belonged to it.

As expected, this graph structure gives us the power to write queries that traverse the relationships in the repository in an easy and natural way.  Unfortunately, the mechanisms that Fedora provides for this are not very performant and so instead almost all lookup functionality falls to: 

### Solr 

### Other Things

## ActiveFedora

## Solr and Solrization 