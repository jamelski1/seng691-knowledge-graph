# SENG 691: Knowledge Graph and Ontology

Companion notebook for the SENG 691 discussion "Knowledge Graphs and Ontologies, and The Big Picture."

`seng691-knowledge-graph.ipynb` builds a small knowledge graph for the terms AI, agent, and software engineering as RDF-style triples, together with an ontology of classes (Discipline, Agent, Artifact) and relations. It then runs two reasoning steps, transitivity over the subfieldOf relation and subclass inheritance, so the graph derives facts that were never typed in, and draws the graph.

The individuals in the graph are real projects: Vibe Agent, which generates a map of a software repository for coding agents, and CAMEL, a multi agent system built for the course.
