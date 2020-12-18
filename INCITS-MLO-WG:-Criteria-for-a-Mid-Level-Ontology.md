This is a working document for the InterNational Committee for Information Technology Standards (INCITS) Ad Hoc Mid-Level Ontology (MLO) Working Group. The goal is to establish a set of criteria and/or heuristics for defining what a mid-level ontology is. 

NB: The numerical ordering of the criteria is solely for the purpose of ease of reference in the discussion. If you would like to suggest a criterion or want to discuss an existing criterion, please use Issue #98 (https://github.com/CommonCoreOntology/CommonCoreOntologies/issues/98).

**A Mid-Level Ontology (MLO) is an ontology that:**
1. is designed to extend a top-level ontology and be extended by multiple domain and/or application ontologies.
2. only includes terms that are common across a variety of domains. (The challenge is to adequately define "variety of domains".)
3. includes terms that are used frequently, and does not contain terms that are much less common.
4. has a domain that can be expressed either as a single class or as a statement composed of classes and an object property within that ontology, such that this class(es) should be at the root level of the ontology with the remainder of the content consisting of only those terms and relations relevant to characterizing entities of this type.
5. limits the depth of coverage by limiting the number of levels of subtypes to a predefined number (e.g. no more than three levels of subtypes should be included for any given term or relation). Rationale: going down a hierarchy means the terms are increasingly specific and therefore less "mid-level".