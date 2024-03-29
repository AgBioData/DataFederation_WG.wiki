## Table of Contents

+ [Documentation](#documentation)
+ [Pros and Cons](#pros-and-cons)
+ [FAIR Principles](#fair-principles)
+ [Example use cases](#example-use-cases)

## Documentation

+ **Technology Description**

  + The Integrated Rule-Oriented Data System (iRODS) is open source data management software used by research, commercial, and governmental organizations worldwide. iRODS is released as a production-level distribution aimed at deployment in mission critical environments. It virtualizes data storage resources, so users can take control of their data, regardless of where and on what device the data is stored. The development infrastructure supports exhaustive testing on supported platforms. The plugin architecture supports microservices, storage systems, authentication, networking, databases, rule engines, and an extensible API.

+ **Learn from an expert**

  + A recorded presentation by Nirav Merchant: <https://youtu.be/BIAxUzWDM_g>

+ **More Information**

  + The iRODS official website: <https://irods.org/>

## Pros and Cons

+ **Cost to setup**

  + Software is free under 3-clause BSD License. 
  + Setup and maintenance may be challenging.

+ **Pros**

  + Data collections access through iRODS client   
  + User-defined metadata can be assigned to data in addition to traditional system metadata
  + Rule-based data and metadata management
  + Secure collaboration through Tickets (controlled public access to data collections), Permissions (analogous to UNIX file system permissions), and Federation (Data federation among iRODS zones) 

+ **Cons**

  + iRODS is geared towards storage and analysis of very large datasets (flatfiles) by collaborative groups. It is likely not suitable for smaller datasets, or highly structured data (e.g. from databases), or for discovery of open (published) data. Also, setup and maintenance likely requires dedicated, trained staff.

## FAIR Principles

+ **Findability** - *Metadata and data should be easy to find for both humans and computers.*

  + [F1](https://www.go-fair.org/fair-principles/f1-meta-data-assigned-globally-unique-persistent-identifiers/) - *(Meta)data are assigned a globally unique and persistent identifier*

  iRODS allows the assignment of persistent identifiers through its publishing capability. [https://irods.org/images/capability_publishing.png](https://irods.org/images/capability_publishing.png)
 

  + [F2](https://www.go-fair.org/fair-principles/f2-data-described-rich-metadata/) - *Data are described with rich metadata (defined by R1 below)*
  
  iRODS allows users to define custom metadata.  

  + [F3](https://www.go-fair.org/fair-principles/f3-metadata-clearly-explicitly-include-identifier-data-describe/) - *Metadata clearly and explicitly include the identifier of the data they describe*

  ? 

  + [F4](https://www.go-fair.org/fair-principles/f4-metadata-registered-indexed-searchable-resource/) - *(Meta)data are registered or indexed in a searchable resource*

  iRODS allows metadata search via the imeta and iquest commands. It also provides indexing capabilities. [https://irods.org/images/capability_indexing.png](https://irods.org/images/capability_indexing.png)


+ **Accessibility** - *Once the user finds the required data, it should be clear how the data can be fully accessed.*

  + [A1](https://www.go-fair.org/fair-principles/metadata-retrievable-identifier-standardised-communication-protocol/) - *(Meta)data are retrievable by their identifier using a standardized communications protocol*

  ?
  
  + [A1.1](https://www.go-fair.org/fair-principles/a1-1-protocol-open-free-universally-implementable/) - *The protocol is open, free, and universally implementable*
    
  ?

  + [A1.2](https://www.go-fair.org/fair-principles/a1-2-protocol-allows-authentication-authorisation-required/) - *The protocol allows for an authentication and authorization procedure, where necessary*
     
  iRODS allows for custom data permissions and access via Tickets, Permissions, and Federation. 

  + [A2](https://www.go-fair.org/fair-principles/a2-metadata-accessible-even-data-no-longer-available/) - *Metadata are accessible, even when the data are no longer available*
     
  ?

+ **Interoperability** - *The data should easily interoperate with other data, as well as applications for analysis, storage, and processing.*

  + [I1](https://www.go-fair.org/fair-principles/i1-metadata-use-formal-accessible-shared-broadly-applicable-language-knowledge-representation/) - *(Meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation.*
     
  ?

  + [I2](https://www.go-fair.org/fair-principles/i2-metadata-use-vocabularies-follow-fair-principles/) - *(Meta)data use vocabularies that follow FAIR principles*
     
  iRODS allows users to define custom metadata - as such iRODS can support metadata using vocabularies that follow FAIR principles.  

  + [I3](https://www.go-fair.org/fair-principles/i3-metadata-include-qualified-references-metadata/) - *(Meta)data include qualified references to other (meta)data*
     
  Including qualified references to other (meta)data is likely possible, but up to the user defining the metadata schema. 

+ **Reusability** - *Metadata and data should be well-described so that they can be replicated and/or combined in different settings.*

  + [R1](https://www.go-fair.org/fair-principles/r1-metadata-richly-described-plurality-accurate-relevant-attributes/) - *(Meta)data are richly described with a plurality of accurate and relevant attributes*

  Rich description is likely possible, and up to the user. 

  + [R1.1](https://www.go-fair.org/fair-principles/r1-1-metadata-released-clear-accessible-data-usage-license/) - *(Meta)data are released with a clear and accessible data usage license*
     
  Associating a data usage license is likely possible, and up to the user.

  + [R1.2](https://www.go-fair.org/fair-principles/r1-2-metadata-associated-detailed-provenance/) - *(Meta)data are associated with detailed provenance*
     
  Detailed provenance description is likely possible, and up to the user.

  + [R1.3](https://www.go-fair.org/fair-principles/r1-3-metadata-meet-domain-relevant-community-standards/) - *(Meta)data meet domain-relevant community standards*
     
  (Meta)data adherence to domain-relevant community standards is likely possible, and up to the user.


## Example use cases

+ Use Case

  + A consortium generates large-scale plant phenotyping datasets, and needs to automate ingest, provide granular access to the data for different user types, associate detailed provenance information with the data processing, storage, and data access. 
