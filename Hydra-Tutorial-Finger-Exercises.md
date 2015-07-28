## Introduction

While I do think that collaborative exercises will be more engaging than more reading + individual work, there are some basics you should have before attempting the exercises that comprise the rest of this tutorial.  This page will present these as concisely as possible.  Do note that significant google-fu may be necessary to complete the tutorial even after reading this.  

## Hydra from 30,000 Feet

Described simply, Hydra is a framework for interacting with two backend services that have distinct but  overlapping areas of responsibility.  These two services are the [Fedora Repository](http://www.fedora-commons.org/) and [Apache Solr](http://lucene.apache.org/solr/).  Almost everything that the Hydra framework implements revolves around easing interaction from Rails with these components.    

### Fedora 

Fedora is to a Hydra project what the relational database is to a more typical Rails application.  It handles creating and persisting domain objects.  In Hydra, Fedora is manipulated through the ActiveFedora library, which is patterned after ActiveRecord. 

Unlike a RDBMS, Fedora does not store data as rows in tables.  It is instead a graph based store, in which every Fedora 'object' (and we'll get into the guts of one later) is a vertex on a directed graph.  The edges of this graph are RDF triples specifying the relationships between objects.  For instance, one object could represent a TAPAS 'Collection' and all content objects related to that collection would assert that they belonged to it.

As expected, this graph structure gives us the power to write queries that traverse the relationships in the repository in an easy and natural way.  Unfortunately, the mechanisms that Fedora provides for this are not very performant and so instead almost all lookup functionality falls to: 

### Solr 

From the docs: "Solr is the popular, blazing-fast, open source enterprise search platform built on Apache Lucene."

Generally, Solr is used to implement speedy, sophisticated<sup>1</sup> text search, which is a single, well scoped area of responsibility.  However, due to Fedora's limitations, Hydra uses Solr to handle almost all querying done by the application.  This means that in addition to being the engine underlying the default search mechanism provided with Hydra, Solr is also used to perform large amounts of application-internal querying (e.g. graph traversals), and the records it returns are often used as read-only proxies for the Fedora objects they represent.  We'll get more into what this means in a moment.

## ActiveFedora

## Solr 

<sub>1: Stemming, fuzzy matching, spell checking, faceting, etc.</sub>