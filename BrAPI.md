## Table of Contents

+ [Documentation](#documentation)
+ [Pros and Cons](#pros-and-cons)
+ [FAIR Principles](#fair-principles)
+ [Example use cases](#example-use-cases)

## Documentation

+ **Technology Description**

  + The Breeding API (BrAPI) project is an effort to enable interoperability among plant breeding databases. BrAPI is a standardized RESTful web service API specification for communicating plant breeding data. This community driven standard is free to be used by anyone interested in plant breeding data management.

+ **Learn from an expert**

  + Recorded presentation from Peter Selby: <https://youtu.be/K8NQehzBTDA>

+ **More Information**

  + The official BrAPI Website: <https://brapi.org>

## Pros and Cons

+ **Cost to setup**

  + The Standard is free to use
  + 1-4 months of development time is required to build a custom implementation, depending on complexity and use case
  + Pre-built implementations and libraries are available to help reduce that development time, maintained by the community

+ **Pros**

  + Represents a domain specific standard, unlike other technologies which are used to define generic data structures
  + Community developed for solving specific Ag/Breeding related use cases
  + Works well with existing databases

+ **Cons**

  + Requires mapping existing data into the standard (rather then just defining the structure of existing data). The mapping process can be complicated and is not always a 1-to-1 match
  + The small/moderate sized community means there are less resources available for support and development

## FAIR Principles

+ **Findability**

  + F1: Supports place holders for Persistent Unique Identifiers for key data types. DOI's are a recommended best practice in the community, but not enforced
  + The BrAPI search schema and interface are used for findability
  + Persistent identifiers are generally stored directly with the metadata records, linked to other data internally
  + FAIDARE is the BrAPI enabled search engine, as well as custom interfaces as needed"

+ **Accessibility**

  + A1: Data accessible using RESTful Web Services (HTTP) with JSON
  + OAuth2 (OpenID) is the recommended best practice for auth
  + Data longevity is not applicable for BrAPI

+ **Interoperability**

  + I1: JSON is used as the knowledge representation language
  + Supports the use of general ontologies for data
  + Metadata is partly BrAPI community vocabulary and partly pre-existing domain specific vocabularies (MIAPPE, MCPD, GA4GH Variants, GeoJSON, etc)
  + BrAPI defines the complete data schema, can be mapped or converted to other schemas

+ **Reusability**

  + R1: Supports place holders for dataset license information, but has no best practice define for licensing.
  + Supports place holders for external links, which can be used to indicate provenance, but has no best practice defined for provenance.

## Example use cases

+ Connect application to database using a standard 

  + Build a single application that can access multiple data sources the same way (FIeld Book App, BrAPPs, QBMS, etc)

+ Transfer data between systems 

  + Synchronize data between databases (brapi-sync) in an automated and standardized way
