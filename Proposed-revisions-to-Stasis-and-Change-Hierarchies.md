# Summary

It is not clear to users of CCO how to use Stasis and Change. For example, how does an instance of Change relate to instances of other processes, such as Act of Motion wherein an object’s location is changing? Since all processes involve some change, how is a Change different from any other process? When an independent continuant is said to be "in stasis”, how is the unchanging dependent entity associated with the independent continuant clearly differentiated from other features of the independent entity? This confusion about usage is due in part to a lack of consistency in the way the terms are defined. For both terms, and their subclasses, there exists an underspecified semantics that does not clearly describe how to relate the unchanging or changing dependent entity to the instance of the Stasis or Change, or its bearer or carrier, or other processes.

In Github issue [#112](https://github.com/CommonCoreOntology/CommonCoreOntologies/issues/112) it was suggested to make Stasis a part of the history of an independent continuant (the bearer of the dependent entity). This idea informs the changes suggested here. By making Stasis and Change unique kinds of processes that are parts of the an independent continuant’s history, we can identity a clear semantic pattern that can be differentiated from others within the ontology. In addition, it is also required that the dependent entity participate in the Stasis or Change.

Proposed changes to the main definitions: 

`Change` =def “A Process that is part of the History of an Independent Continuant, and has participant some dependent Continuant that during the Change either increases or decreases in intensity, or begins or ceases to exist, and inheres in or generically depends on that Independent Continuant.”

`Stasis` =def “A Process that is part of the History of an Independent Continuant, and has participant some dependent Continuant that endures in a relatively unchanging condition and inheres in or generically depends on that Independent Continuant.”

This initial revision results in the redefining of most of the definitions for the top and mid-level terms in the hierarchies. The lowest level terms, e.g., ‘Stasis of Fully Mission Capable’ are left as is for now. Only the direct subclasses of Change are kept, the remaining ones are deleted as they are all redundant equivalencies providing no benefit to users. 

Proposed changes are available in branch `stasis-change` and can be compared to the current release [here](https://github.com/CommonCoreOntology/CommonCoreOntologies/compare/stasis-change)

# Complete list of Additions and Deletions


### [Change](http://www.ontologyrepository.com/CommonCoreOntologies/Change)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Process in which some independent continuant endures and 1) one or more of the dependent entities it bears increase or decrease in intensity, 2) the entity begins to bear some dependent entity or 3) the entity ceases to bear some dependent entity."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Process that is part of the History of an Independent Continuant, and has participant some dependent Continuant that during the Change either increases or decreases in intensity, or begins or ceases to exist, and inheres in or generically depends on that Independent Continuant."@en 


### [Damaged Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/DamagedStasis)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which some Independent Continuant bears a Quality or Realizable Entity that has suffered impairment (i.e., a decrease or loss) due to a previous action or event such that the Independent Continuant is now of lesser value, usefulness, or functionality."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which the functionality or value of some Independent Continuant has decreased a result of some Change to a Specifically Dependent Continuant it bears."@en 


### [Decrease of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which some Independent Continuant has a decrease in the level of some Dependent Continuant that it bears."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which the participating dependent Continuant is decreasing relative to the start of the Change."@en 


### [Decrease of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDisposition)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Realizable Entity in which some Independent Continuant has a decrease of some Disposition it bears."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Disposition"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Decrease of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDisposition) 

- [Decrease of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDisposition) SubClassOf [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity) 



### [Decrease of Function](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfFunction)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Realizable Entity in which some Independent Continuant has a decrease of some Function that it bears."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Function"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Decrease of Function](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfFunction) 

- [Decrease of Function](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfFunction) SubClassOf [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity) 



### [Decrease of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfGenericallyDependentContinuant)
#### Removed
- [comment](http://www.w3.org/2000/01/rdf-schema#comment): "For the most part Generically Dependent Continuants do not inhere in their bearers over some continuous scale. The primary exception is religion and this class allows annotation of those cases where an Agent is described as becoming less religious. Other cases would include the decrease of an organization's bearing of some objective."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Generically Dependent Continuant"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Dependent Continuant in which some Independent Continuant has a decrease in the level of a Generically Dependent Continuant that it bears."@en 

- Class: [Decrease of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfGenericallyDependentContinuant) 

- [Decrease of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfGenericallyDependentContinuant) SubClassOf [Decrease of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDependentContinuant) 



### [Decrease of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfQuality)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Quality"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Specifically Dependent Continuant in which some Independent Continuant has a decrease of some Quality that it bears."@en 

- [example of usage](http://www.ontologyrepository.com/CommonCoreOntologies/example_of_usage): "Weight Loss, Decreasing Temperature, decreasing color intensity, loss of structural integrity" 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Decrease of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfQuality) 

- [Decrease of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfQuality) SubClassOf [Decrease of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfSpecificallyDependentContinuant) 



### [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Realizable Entity"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Specifically Dependent Continuant in which some Independent Continuant has a decrease of some Realizable Entity that it bears."@en 

- Class: [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity) 

- [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity) SubClassOf [Decrease of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfSpecificallyDependentContinuant) 



### [Decrease of Role](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRole)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Role"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Realizable Entity in which some Independent Continuant has a decrease of some Role that it bears."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Decrease of Role](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRole) 

- [Decrease of Role](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRole) SubClassOf [Decrease of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfRealizableEntity) 



### [Decrease of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfSpecificallyDependentContinuant)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Decrease of Dependent Continuant in which some Independent Continuant has a decrease in some Specifically Dependent Continuant that it bears."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Decrease of Specifically Dependent Continuant"@en 

- Class: [Decrease of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfSpecificallyDependentContinuant) 

- [Decrease of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfSpecificallyDependentContinuant) SubClassOf [Decrease of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/DecreaseOfDependentContinuant) 



### [Enhanced Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/EnhancedStasis)

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which the functionality or value of some Independent Continuant has increased a result of some Change to a Specifically Dependent Continuant it bears."@en 


### [Gain of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which an Independent Continuant becomes the bearer or carrier of some Dependent Continuant."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which the participating dependent Continuant comes into existence at the start of the Change."@en 


### [Gain of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDisposition)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Realizable Entity in which some Independent Continuant becomes the bearer of some Disposition."@en 

- [comment](http://www.w3.org/2000/01/rdf-schema#comment): "This class should be used to demarcate the start of the temporal interval (through the occurs_on property) that the Entity bears the Disposition."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Disposition"@en 

- Class: [Gain of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDisposition) 

- [Gain of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDisposition) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([has disposition](http://purl.obolibrary.org/obo/RO_0000091) some [disposition](http://purl.obolibrary.org/obo/BFO_0000016))) 

- [Gain of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDisposition) SubClassOf [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) 



### [Gain of Function](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfFunction)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Function"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [comment](http://www.w3.org/2000/01/rdf-schema#comment): "This class should be used to demarcate the start of the temporal interval (through the occurs_on property) that the Entity bears the Function."@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Realizable Entity in which some Independent Continuant becomes the bearer of some Function."@en 

- Class: [Gain of Function](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfFunction) 

- [Gain of Function](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfFunction) SubClassOf [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) 

- [Gain of Function](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfFunction) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([has function](http://purl.obolibrary.org/obo/RO_0000085) some [function](http://purl.obolibrary.org/obo/BFO_0000034))) 



### [Gain of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfGenericallyDependentContinuant)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Generically Dependent Continuant"@en 

- [example of usage](http://www.ontologyrepository.com/CommonCoreOntologies/example_of_usage): "A Person forms a Plan, A Person is initiated into a Religion, A photgraphic image is produced." 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Dependent Continuant wherein some Independent Continuant becomes the carrier of some Generically Dependent Continuant."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Gain of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfGenericallyDependentContinuant) 

- [Gain of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfGenericallyDependentContinuant) SubClassOf [Gain of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDependentContinuant) 

- [Gain of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfGenericallyDependentContinuant) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([is carrier of](http://purl.obolibrary.org/obo/RO_0010002) some [generically dependent continuant](http://purl.obolibrary.org/obo/BFO_0000031))) 



### [Gain of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfQuality)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Specifically Dependent Continuant in which an Independent Continuant becomes the bearer of some Quality."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Quality"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [example of usage](http://www.ontologyrepository.com/CommonCoreOntologies/example_of_usage): "A person becoming pregnant." 

- Class: [Gain of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfQuality) 

- [Gain of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfQuality) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([has quality](http://purl.obolibrary.org/obo/RO_0000086) some [quality](http://purl.obolibrary.org/obo/BFO_0000019))) 

- [Gain of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfQuality) SubClassOf [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant) 



### [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Realizable Entity"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Specifically Dependent Continuant in which some Independent Continuant becomes the bearer of some Realizable Entity."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [example of usage](http://www.ontologyrepository.com/CommonCoreOntologies/example_of_usage): "An informant becomes unreliable (disposition), A person begins to speak French (function), a person becomes a welder (role)." 

- Class: [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) 

- [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([bearer of](http://purl.obolibrary.org/obo/RO_0000053) some [realizable entity](http://purl.obolibrary.org/obo/BFO_0000017))) 

- [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) SubClassOf [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant) 



### [Gain of Role](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRole)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Realizable Entity in which some Independent Continuant becomes bearer of some Role."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Role"@en 

- [comment](http://www.w3.org/2000/01/rdf-schema#comment): "This class should be used to demarcate the start of the temporal interval (through the occurs_on property) that the Entity bears the Role."@en 

- Class: [Gain of Role](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRole) 

- [Gain of Role](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRole) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([has role](http://purl.obolibrary.org/obo/RO_0000087) some [role](http://purl.obolibrary.org/obo/BFO_0000023))) 

- [Gain of Role](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRole) SubClassOf [Gain of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfRealizableEntity) 



### [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Gain of Dependent Continuant in which some Independent Continuant becomes the bearer of some Specifically Dependent Continuant."@en 

- [example of usage](http://www.ontologyrepository.com/CommonCoreOntologies/example_of_usage): "A Person becomes pregnant (gain of quality), A person becomes forgetful (gain of disposition), A vehicle becomes amphibious (gain of function), A Person becomes a Database Administrator (gain of role)." 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Gain of Specifically Dependent Continuant"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant) 

- [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant) SubClassOf [Gain of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfDependentContinuant) 

- [Gain of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/GainOfSpecificallyDependentContinuant) SubClassOf [has participant](http://purl.obolibrary.org/obo/RO_0000057) some 
([independent continuant](http://purl.obolibrary.org/obo/BFO_0000004) and ([bearer of](http://purl.obolibrary.org/obo/RO_0000053) some [specifically dependent continuant](http://purl.obolibrary.org/obo/BFO_0000020))) 



### [Increase of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which some Independent Continuant has an increase in the level of some Dependent Continuant that it bears."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which the participating dependent Continuant is increasing relative to the start of the Change."@en 


### [Increase of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDisposition)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Realizable Entity in which some Independent Continuant has an increase of some Disposition that it bears."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Disposition"@en 

- Class: [Increase of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDisposition) 

- [Increase of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDisposition) SubClassOf [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity) 



### [Increase of Function](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfFunction)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Function"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Realizable Entity in which some Independent Continuant has an increase of some Function that it bears."@en 

- Class: [Increase of Function](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfFunction) 

- [Increase of Function](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfFunction) SubClassOf [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity) 



### [Increase of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfGenericallyDependentContinuant)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Dependent Continuant in which some Independent Continuant has an increase of some Generically Dependent Continuant that it bears."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Generically Dependent Continuant"@en 

- Class: [Increase of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfGenericallyDependentContinuant) 

- [Increase of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfGenericallyDependentContinuant) SubClassOf [Increase of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDependentContinuant) 



### [Increase of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfQuality)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Specifically Dependent Continuant in which some Indpendent Continuant has an increase of some Quality that it bears."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Quality"@en 

- Class: [Increase of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfQuality) 

- [Increase of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfQuality) SubClassOf [Increase of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfSpecificallyDependentContinuant) 



### [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Realizable Entity"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Specifically Dependent Continuant in which some Independent Continuant has an increase of some Realizable Entity that it bears."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity) 

- [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity) SubClassOf [Increase of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfSpecificallyDependentContinuant) 



### [Increase of Role](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRole)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Role"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Realizable Entity in which some Independent Continuant has an increase of some Role that it bears."@en 

- Class: [Increase of Role](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRole) 

- [Increase of Role](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRole) SubClassOf [Increase of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfRealizableEntity) 



### [Increase of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfSpecificallyDependentContinuant)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Increase of Specifically Dependent Continuant"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "An Increase of Dependent Continuant in which some Independent Continuant has an increase of some Specifically Dependent Continuant that it bears."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Increase of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfSpecificallyDependentContinuant) 

- [Increase of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfSpecificallyDependentContinuant) SubClassOf [Increase of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/IncreaseOfDependentContinuant) 



### [Loss of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which some Independent Continuant ceases to be the bearer or carrier of some Dependent Continuant."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Change in which the participating dependent Continuant ceases to exist at the end of the Change."@en 


### [Loss of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDisposition)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Disposition"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Realizable Entity in which some Independent Continuant ceases to be the bearer of some Disposition."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Loss of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDisposition) 

- [Loss of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDisposition) SubClassOf [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity) 



### [Loss of Function](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfFunction)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Realizable Entity in which some Independent Continuant ceases to be the bearer of some Function."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Function"@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Loss of Function](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfFunction) 

- [Loss of Function](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfFunction) SubClassOf [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity) 



### [Loss of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfGenericallyDependentContinuant)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Generically Dependent Continuant"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Dependent Continuant in which some Independent Continuant ceases to be the carrier of some Generically Dependent Continuant."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Loss of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfGenericallyDependentContinuant) 

- [Loss of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfGenericallyDependentContinuant) SubClassOf [Loss of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDependentContinuant) 



### [Loss of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfQuality)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Specifically Dependent Continuant in which some Independent Continuant ceases to be the bearer of some Quality."@en 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Quality"@en 

- Class: [Loss of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfQuality) 

- [Loss of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfQuality) SubClassOf [Loss of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfSpecificallyDependentContinuant) 



### [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Realizable Entity"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Specifically Dependent Continuant in which some Independent Continuant ceases to be the bearer of some Realizable Entity."@en 

- Class: [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity) 

- [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity) SubClassOf [Loss of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfSpecificallyDependentContinuant) 



### [Loss of Role](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRole)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Role"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Realizable Entity in which some Independent Continuant ceases to be the bearer of some Role."@en 

- Class: [Loss of Role](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRole) 

- [Loss of Role](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRole) SubClassOf [Loss of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfRealizableEntity) 



### [Loss of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfSpecificallyDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Loss of Dependent Continuant in which some Independent Continuant ceases to be the bearer of some Specifically Dependent Continuant."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Loss of Specifically Dependent Continuant"@en 

- Class: [Loss of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfSpecificallyDependentContinuant) 

- [Loss of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfSpecificallyDependentContinuant) SubClassOf [Loss of Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/LossOfDependentContinuant) 



### [Nominal Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/NominalStasis)

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which the functionality or value of some Independent Continuant is within a designed, expected, or acceptable range as a result of the relatively unchanging condition of one or more Specifically Dependent Continuants it bears."@en 


### [Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/Stasis)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Process in which one or more Independent Continuants endure in an unchanging condition."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Process that is part of the History of an Independent Continuant and has participant some dependent Continuant that endures in a relatively unchanging condition and inheres in or generically depends on that Independent Continuant."@en 


### [Stasis of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfDisposition)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Realizable Entity in which some Independent Continuant bears some Disposition that remains unchanged during a Temporal Interval."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Stasis of Disposition"@en 

- Class: [Stasis of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfDisposition) 

- [Stasis of Disposition](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfDisposition) SubClassOf [Stasis of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRealizableEntity) 



### [Stasis of Function](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfFunction)
#### Removed
- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- [label](http://www.w3.org/2000/01/rdf-schema#label): "Stasis of Function"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Realizable Entity in which some Independent Continuant bears some Function that remains unchanged during a Temporal Interval."@en 

- Class: [Stasis of Function](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfFunction) 

- [Stasis of Function](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfFunction) SubClassOf [Stasis of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRealizableEntity) 



### [Stasis of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfGenericallyDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis in which some Independent Continuant bears some Generically Dependent Continuant that remains unchanged during a Temporal Interval."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis in which the participant is a Generically Dependent Continuant."@en 

- [Stasis of Generically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfGenericallyDependentContinuant) EquivalentTo [Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/Stasis) and ([has participant](http://purl.obolibrary.org/obo/RO_0000057) some [generically dependent continuant](http://purl.obolibrary.org/obo/BFO_0000031)) 


### [Stasis of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfQuality)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which some Independent Continuant bears some Quality that remains unchanged during a Temporal Interval."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which the participant is a Quality."@en 

- [Stasis of Quality](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfQuality) EquivalentTo [Stasis of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfSpecificallyDependentContinuant) and ([has participant](http://purl.obolibrary.org/obo/RO_0000057) some [quality](http://purl.obolibrary.org/obo/BFO_0000019)) 


### [Stasis of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRealizableEntity)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which some Independent Continuant bears some Realizable Entity that remains unchanged during a Temporal Interval."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Specifically Dependent Continuant in which the participant is a Realizable Entity."@en 

- [Stasis of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRealizableEntity) EquivalentTo [Stasis of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfSpecificallyDependentContinuant) and ([has participant](http://purl.obolibrary.org/obo/RO_0000057) some [realizable entity](http://purl.obolibrary.org/obo/BFO_0000017)) 


### [Stasis of Role](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRole)
#### Removed
- [label](http://www.w3.org/2000/01/rdf-schema#label): "Stasis of Role"@en 

- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis of Realizable Entity in which some Independent Continuant bears some Role that remains unchanged during a Temporal Interval."@en 

- [is curated in ontology](http://www.ontologyrepository.com/CommonCoreOntologies/is_curated_in_ontology): "http://www.ontologyrepository.com/CommonCoreOntologies/Mid/EventOntology"^^[anyURI](http://www.w3.org/2001/XMLSchema#anyURI) 

- Class: [Stasis of Role](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRole) 

- [Stasis of Role](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRole) SubClassOf [Stasis of Realizable Entity](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfRealizableEntity) 



### [Stasis of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfSpecificallyDependentContinuant)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis in which some Independent Continuant bears some Specifically Dependent Continuant that remains unchanged during a Temporal Interval."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Stasis in which the participant is a Specifically Dependent Continuant."@en 

- [Stasis of Specifically Dependent Continuant](http://www.ontologyrepository.com/CommonCoreOntologies/StasisOfSpecificallyDependentContinuant) EquivalentTo [Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/Stasis) and ([has participant](http://purl.obolibrary.org/obo/RO_0000057) some [specifically dependent continuant](http://purl.obolibrary.org/obo/BFO_0000020)) 


### [Wounded Stasis](http://www.ontologyrepository.com/CommonCoreOntologies/WoundedStasis)
#### Removed
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Damaged Stasis in which a Person or other organism is the bearer of a Quality or Realizable Entity that has suffered impairment (i.e., a decrease or loss) due to an injuring event."@en 

#### Added
- [definition](http://www.ontologyrepository.com/CommonCoreOntologies/definition): "A Damaged Stasis in which an Organism has suffered impairment due to an injuring event that resulted in a change to one or more of the dependent Continuants it bears."@en 
