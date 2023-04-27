## Acknowledgements 

### Editors:
* Daniela Rosu
* Mariel Marshall

### Contributors:
Contributions have been made by members of the PAIR-CG community group, including: 
* Marie-Pier Blain
* Sarah Bay-Cheng
* Tyler Graham
* William Wilson Jones
* Frédéric Julien
* Tammy Lee
* Caitlin Troughton

We acknowledge the support of the Canada Council for the Arts

[Copyright](https://www.w3.org/Consortium/Legal/ipr-notice#Copyright) ©  2023 PAIR-CG
W3C[ liability](https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer),[ trademark](https://www.w3.org/Consortium/Legal/ipr-notice#W3C_Trademarks) and[ document use](https://www.w3.org/Consortium/Legal/copyright-documents) rules apply

# Abstract
MiLOPA is an ontology for representing knowledge in the performing arts domain. 
The MiLOPA ontology is available here: [https://github.com/pair-cg/milopa](https://github.com/pair-cg/milopa)

## Status of This Document

This section describes the status of this document at the time of its publication. Other documents may supersede this document. 

This is a Public Draft of a document prepared by the PAIR-CG. The document is prepared following W3C conventions. This document is not a standard. This document is distributed for review and comment. This document is subject to change without notice. Recipients of this document are invited to submit, with their comments, notification of any relevant patent rights of which they are aware and to provide supporting documentation. You can send comments to the PAIR-CG mailing list. 

This publication does not imply endorsement by the W3C Membership. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. 

The disclosure obligations of the Participants of this group are described in the PAIR-CG charter. This document is governed by the[ 1 March 2019 W3C Process Document](https://www.w3.org/2019/Process-20190301/).

Summary
1.1 Background

“Live performance presents unique ontological challenges. We have not truly experienced a play unless we have seen a performance of it, and yet we cannot point to any particular performance and correctly say, “There is the play,” without having excluded something central. (Doty 2013)”

The exchange of information in the performing arts domain is permeated by complex concepts which contain a great deal of ambiguity. Reducing or eliminating the ambiguity in communication has the potential to effect significant positive changes in various applications such as search, discovery, the archiving of works, assessing the social impact of the arts, and the research associated with it, as well as enabling data analytics and accountability.

Performing arts stakeholders should be able to employ representational frameworks that enable them to describe and share their information effectively. This will not only improve human-centred communication but also technology-based interactions because software agents need computer-interpretable descriptions of what the information represents (its meaning) in order to make effective use of the information.  As such, an important goal for a performing arts  representational framework is to establish a framework within which these descriptions can be made and shared. 

The representational framework put forward in this document, a Mid-Level Ontology for the Performing Arts (MiLOPA), was developed in order to help improve communication exchanges. MiLOPA’s contribution is providing clear, formal definitions for complex concepts and properties. The representational framework is made available using the formal structuring mechanisms of the Ontology Web Language (OWL), which provides an appropriate, Web-compatible approach.



We will sometimes refer to MILOPA as a language for describing performing arts knowledge, reflecting the fact that it provides a standard vocabulary that can be used (together with the other aspects of the OWL) to create descriptions.

In responding to the challenge of representing knowledge in the performing arts domain, we must ask ourselves how well existing (formal and informal) frameworks are working to represent important concepts in the domain and how new modes of thinking may address existing gaps. 

In what follows, we will motivate the framework with sample tasks that it is designed to support. The ontology is an evolving thing that continues to make connections to other development efforts, such as those building ontologies of time, schedules, resources, etc.

The intent of the PAIR-CG is not to introduce a tool to enforce rigid linguistic constraints in everyday communication in the performing arts. MiLOPA is intended as a framework that can be used to reduce ambiguity in communication and which can be computer-interpretable.  It is for this reason that new or modified words have been used to name classes and properties. This was done to reduce the friction around word choice. 

For example, in the performing arts, people often use the word ‘production’ with various meanings, and it can be a loaded term. Take for example: 

“Did you see that amazing production of Controlled Damage by Andrea Scott?”
What production elements (costumes, set, props) did you like most?

The word production requires disambiguation in these two instances. Rather than using a different word in each case, MiLOPA has two different classes that can be used to disambiguate the two meanings. Using MiLOPA to achieve this, the two usages could be clarified like so:

Did you see that amazing production [pair-cg: PERFORMANCE_WORK] of Controlled Damage by Andrea Scott?”
What production elements [pair-cg TANGIBLE_REALIZATION_ELEMENT] did you like most?

The MiLOPA ontology is not provided as an extensive resource of terms that can be used for all possible instances. Rather it has been constructed as a selection of mid-level concepts chosen for their potential as a foundation or base that future work can build off of. This is why common concepts such as a show’s ‘title’ or ‘door time’ are not present in this ontology. Instead, this ontology has focused on disambiguating concepts surrounding that which is performed from the performance itself. Entire branches, or nodes as they are called in this work, have been indicated for future development.

Additionally, there are many contexts for creating an ontology. This ontology was created specifically for the context of sharing information in the performing arts domain. There are many use cases for the sharing of information, such as promoting a show on a website, archiving a show in a repository, or having a show appear in a search engine query. The intent of MiLOPA is to facilitate the management of information, including publishing, storing and retrieval.

## Using MiLOPA 
MiLOPA puts forward names for classes as well as definitions. 
The framework can be used in a confirmant capacity, or not. For example, an individual may choose to use the term ‘production’ and point to MiLOPA’s class of PERFORMANCE_WORK for the definition. This would be an example of a non confirmant use of the ontology. If the person used the term ‘PERFORMANCE_WORK’ in their data model and pointed to MiLOPA’s class ‘PERFORMANCE_WORK’, here we would have a confirmant case. 

Additionally, the ontology can be used as a data model, or as a backbone for a data model to be built off of.

## Definitions 	
The following terms and phrases are used throughout this document in the sense listed below. Readers will most likely not fully understand these definitions without also reading through the remainder of the PRISM documentation package. 

<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-a351d212-7fff-9d37-34cd-ac4b0db31f49">

Authority File | One of the forms of a controlled vocabulary, in which a list of uniquely identified entities, such as companies, authors, countries, employees, or customers, is maintained over time.
-- | --
Content | Content, as it is used in the PRISM Specification, is a non-normative term assumed to be a resource or a collection of resources.
Content Provider | A publisher, business, portal site, person or entity making content available in any medium.
Controlled Vocabulary | A list of uniquely identified terms with known meaning. The list itself has a defined maintenance procedure and restricted update access. For example, an employee database is one type of controlled vocabulary. The list of terms (staff names) is uniquely identified (employee number) and is maintained by a known procedure and staff (the HR department). There are two major types of controlled vocabularies - authority files and taxonomies.
Metadata | Information about a resource. In this specification, metadata is expressed as one or more properties.
Property | A field with a defined meaning used to describe a resource. A property plus the value of that property for a specific resource is a statement about that resource. [W3C-RDF]
Resource | Text, graphics, sound, video or anything else that can be identified with a URI or other identification scheme. The PRISM Specification uses this term because it is not used in casual writing, so it can be used unambiguously in the PRISM Specification.
Statement | An assertion about a resource. Typically, statements assert that relations such as "part of" exist between resources, or that a resource has a particular value of a property, such as a "format" of "text/html.".
Taxonomy | One of the forms of a controlled vocabulary, in which the uniquely identified concepts are arranged in a hierarchy that represents the relations between more specific and more general concepts.
</div>

<h3 dir="ltr" style="line-height:1.38;text-align: justify;margin-top:16pt;margin-bottom:4pt;" id="docs-internal-guid-635f6f95-7fff-10d4-70f8-698629f1110d"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Notation and Namespaces</span></h3><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Classes and properties from the </span><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:#ffff00;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">[]</span><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> are denoted in this specification using</span><a href="https://www.w3.org/TR/curie/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> </span><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Compact URIs</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> [</span><a href="https://www.w3.org/TR/2020/NOTE-vocab-owl-time-rel-20200707/#bib-curie" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">curie</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">].&nbsp;</span></p><p dir="ltr" style="line-height:1.38;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The namespace for all classes and properties in MiLOPA is [...]</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">MiLOPA </span><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">extends and uses terms from other vocabularies. The table below indicates the full list of namespaces and prefixes used in this document.</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Prefix | Namespace | Reference
-- | -- | --
dct | http://purl.org/dc/terms/ | [DC11]
rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# | [RDF-CONCEPTS]
rdfs | http://www.w3.org/2000/01/rdf-schema# | [RDF-SCHEMA]
org | http://www.w3.org/ns/org# | [org]
owl | http://www.w3.org/2002/07/owl# | [OWL2-PRIMER]
skos | http://www.w3.org/2004/02/skos/core# | [SKOS-REFERENCE]
time | http://www.w3.org/2006/time# | [OWL-TIME]

</div>Notation and Namespaces

Classes and properties from the [] are denoted in this specification using[ Compact URIs](https://www.w3.org/TR/curie/) [[curie](https://www.w3.org/TR/2020/NOTE-vocab-owl-time-rel-20200707/#bib-curie)]. 
The namespace for all classes and properties in MiLOPA is [...]

The MiLOPA extends and uses terms from other vocabularies. The table below indicates the full list of namespaces and prefixes used in this document.

Prefix
Namespace
Reference
dct
http://purl.org/dc/terms/
[[DC11](https://www.w3.org/TR/vocab-org/#bib-DC11)]
 rdf
[http://www.w3.org/1999/02/22-rdf-syntax-ns#](http://www.w3.org/1999/02/22-rdf-syntax-ns)
[[RDF-CONCEPTS](https://www.w3.org/TR/vocab-org/#bib-RDF-CONCEPTS)]
 rdfs
[http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema)
[[RDF-SCHEMA](https://www.w3.org/TR/vocab-org/#bib-RDF-SCHEMA)]
org
[http://www.w3.org/ns/org#](http://www.w3.org/ns/org)
  [[org](https://www.w3.org/TR/vocab-org/#org:Organization)]
owl
[http://www.w3.org/2002/07/owl#](http://www.w3.org/2002/07/owl)
[[OWL2-PRIMER](https://www.w3.org/TR/vocab-org/#bib-OWL2-PRIMER)]
skos
[http://www.w3.org/2004/02/skos/core#](http://www.w3.org/2004/02/skos/core)
[[SKOS-REFERENCE](https://www.w3.org/TR/vocab-org/#bib-SKOS-REFERENCE)]
time
[http://www.w3.org/2006/time#](http://www.w3.org/2006/time)
[[OWL-TIME](https://www.w3.org/TR/vocab-org/#bib-OWL-TIME)]