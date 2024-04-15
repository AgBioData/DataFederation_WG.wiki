## Table of Contents

+ [Documentation](#documentation)
+ [Pros and Cons](#pros-and-cons)
+ [FAIR Principles](#fair-principles)
+ [Example use cases](#example-use-cases)

## Documentation

+ **Technology Description**

  + (From <https://urgi.versailles.inrae.fr/faidare/about>) The purpose of this portal is to facilitate the discoverability of public data on plant biology from a federation of established data repositories. It is based on the Breeding API (BrAPI) specifications and facilitates the access to genotype and phenotype datasets for crop and forest plants through an easy to use web interface. It also provides a standard interface that can be accessed programmatically through web services. It is an extension of the generic Data-Discovery portal, a web portal that allows finding any type of data across several databases through a lightweight keyword based search. FAIDARE offers more detailed search and data retrieval capabilities and it takes advantage of the growing adoption of the BrAPI.

+ **Learn from an expert**

  + A recorded presentation by Cyril Pommier: <https://youtu.be/a2Fetp2iZKA>

+ **More Information**

  + The Faidare website: <https://urgi.versailles.inrae.fr/faidare/>

## Pros and Cons

+ **Cost to setup**

  + The cost of joining the existing federation greatly depends on the level of technical expertise and resource available. Could be anywhere from one week to 6 months worth of work.
  + Independently setting up the data-discovery software: software is free, setup and maintenance costs unknown. 
  + Both options will likely incur costs related to metadata curation.

+ **Pros**

  + increases findability of data; 
  + facilitates accessibility as data and metadata need to be accessible to be used in Faidare; 
  + use of Brapi schema can help with interoperability and reusability

+ **Cons**

  + Curating/structuring data and metadata to follow the Brapi schema may take time

## FAIR Principles


+ **Findability** - *Metadata and data should be easy to find for both humans and computers.*

  + [F1](https://www.go-fair.org/fair-principles/f1-meta-data-assigned-globally-unique-persistent-identifiers/) - *(Meta)data are assigned a globally unique and persistent identifier*

    Persistent identifiers can be stored; generating them is up to the providing database.

  + [F2](https://www.go-fair.org/fair-principles/f2-data-described-rich-metadata/) - *Data are described with rich metadata (defined by R1 below)*
  
    Faidare supports the BrAPI format, including metadata. 

  + [F3](https://www.go-fair.org/fair-principles/f3-metadata-clearly-explicitly-include-identifier-data-describe/) - *Metadata clearly and explicitly include the identifier of the data they describe*

    A URI is associated with the metadata.

  + [F4](https://www.go-fair.org/fair-principles/f4-metadata-registered-indexed-searchable-resource/) - *(Meta)data are registered or indexed in a searchable resource*

    Faidare provides a joint elasticsearch engine.

+ **Accessibility** - *Once the user finds the required data, it should be clear how the data can be fully accessed.*

  + [A1.1](https://www.go-fair.org/fair-principles/a1-1-protocol-open-free-universally-implementable/) - *The protocol is open, free, and universally implementable*
    
    FAIDARE uses a standardized, open, freely available communication protocol.

  + [A1.2](https://www.go-fair.org/fair-principles/a1-2-protocol-allows-authentication-authorisation-required/) - *The protocol allows for an authentication and authorization procedure, where necessary*
     
    The primary use case for FAIDARE is for published/public data - therefore, authentication and authorization should not be necessary.

  + [A2](https://www.go-fair.org/fair-principles/a2-metadata-accessible-even-data-no-longer-available/) - *Metadata are accessible, even when the data are no longer available*
     
    Metadata persistence is the responsibility of the original data provider.

+ **Interoperability** - *The data should easily interoperate with other data, as well as applications for analysis, storage, and processing.*

  + [I1](https://www.go-fair.org/fair-principles/i1-metadata-use-formal-accessible-shared-broadly-applicable-language-knowledge-representation/) - *(Meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation.*
     
    The language for knowledge representation is JSON.

  + [I2](https://www.go-fair.org/fair-principles/i2-metadata-use-vocabularies-follow-fair-principles/) - *(Meta)data use vocabularies that follow FAIR principles*
     
    Data need to be structured in FAIDARE - typically the BrAPI format is recommended.

  + [I3](https://www.go-fair.org/fair-principles/i3-metadata-include-qualified-references-metadata/) - *(Meta)data include qualified references to other (meta)data*
     
    FAIDARE is designed to display data from multiple compatible systems in one location. 

+ **Reusability** - *Metadata and data should be well-described so that they can be replicated and/or combined in different settings.*

  + [R1](https://www.go-fair.org/fair-principles/r1-metadata-richly-described-plurality-accurate-relevant-attributes/) - *(Meta)data are richly described with a plurality of accurate and relevant attributes*

    FAIDARE supports rich (meta)data; (meta)data description itself is up to the providing database.

  + [R1.1](https://www.go-fair.org/fair-principles/r1-1-metadata-released-clear-accessible-data-usage-license/) - *(Meta)data are released with a clear and accessible data usage license*
     
    FAIDARE can likely display a license, but generating it is up to the providing database.

  + [R1.2](https://www.go-fair.org/fair-principles/r1-2-metadata-associated-detailed-provenance/) - *(Meta)data are associated with detailed provenance*
     
    Provenance can be displayed in FAIDARE, but generating it is likely up to the providing database.

  + [R1.3](https://www.go-fair.org/fair-principles/r1-3-metadata-meet-domain-relevant-community-standards/) - *(Meta)data meet domain-relevant community standards*

    BrAPI requirement helps partially meet domain-specific metadata requirements.

## Example use cases

+ Joining the existing federation

  + A database curating plant genotype, phenotype, germplasm data and metadata wants to make their data more findable by the scientific community.

+ Establishing a new federation 

  + A group of data repositories with similar data types want to have a system for searching across all resources simultaneously. 
