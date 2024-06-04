# Data federation technology overview

The AgBioData Data Federation Training Working Group was tasked with developing training material for the AgBioData Community on different solutions for data sharing and data federation. Below is the compiled results of that 12 month effort. This is not an exhaustive list, but the technologies described here represent the most used data sharing techniques within the agricultural, breeding, and scientific community. 

## How to use this resource

Each page listed below contains a short description of the technology, a recorded presentation by an expert, a subjective cost estimate, pros, cons, example use cases, and an assessment of how the technology promotes FAIR data. 

This web page should act as a beginners guide to data sharing technologies. Use this resource to simply browse and see what is available. Or use it as a comparison tool when trying to decide which technology is best for a new use case. 

## Technologies to Explore

|                                      | Project Website                                             | Pros                                                                                                       | Cons                                                                                                              |
|--------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| [Faidare](Faidare)                   | [Public Faidare](https://urgi.versailles.inrae.fr/faidare/) | - Increases data findability and accessability <br> - Can connect to existing systems                      | - Supports data discovery only, no other data management features                                                 |
| [iRODS](iRODS)                       | [irods.org](https://irods.org/)                             | - Can manage large datasets <br> - Robust access management and collaboration                              | - Not suitable for small or highly structured datasets <br> - Setup and maintenance may require dedicated staff   |
| [RDF, YARRRML, <br> & Shallot)](RDF) | [RDF 1.1 Primer](https://www.w3.org/TR/rdf11-primer/)       | - Privacy preserving data sharing <br> - Very flexible metadata                                            | - Semantic models can be difficult to setup <br> - Strict data structure requirements shared between stakeholders |
| [BrAPI](BrAPI)                       | [brapi.org](https://brapi.org)                              | - Represents a domain specific standard <br> - Good as an addon to existing systems                        | - Requires custom development work <br> - Mapping existing data models to the standard can be time consuming      |
| [GraphQL](GraphQL)                   | [graphql.org](https://graphql.org)                          | - Robust querying language for precise results <br> - Easy integration from multiple sources               | - Specific data model must be developed first <br> - Compute time/space complexity for large or complex datasets  |
| [Globus](Globus)                     | [globus.org](https://www.globus.org/)                       | - Strong emphasis on data sharing and data transfer <br> - Well suited for large datasets and large files  | - Built for file sharing, not database access <br> - Not useful for data discovery                                |
| [SOLID](SOLID)                       | [solidproject.org](https://solidproject.org/)               | - Open source standards built on existing tech <br> - Very strong security, ownership, and access controls | - Still a developing technology <br> - No specific data standards or tools for biological or PGR data             |

## Feedback

Questions, comments, concerns, and general feedback about this documentation are welcome and encouraged. You can post comments publicly in the [Issues Board](https://github.com/AgBioData/DataFederation_WG/issues/new) or contact the AgBioData group directly with the [Contact Form](https://www.agbiodata.org/contact).
