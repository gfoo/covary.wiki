### Introduction

The aim of Corpus Variation History project is to provide services allowing to study the variation of the content of a text corpus over time.

A corpus is modified over time in different ways: add text, remove text, modify existing text content.

Corpus analyzers allow to compute metrics representing a corpus at a certain point in time. 

### Software architecture

[[https://github.com/gfoo/covary/blob/main/docs/architecture.png|alt=Distributed services]]
  
The software is composed of distributed components implementing services such as:
- Corpus probe: retrieve corpus content (from external sources like Twitter, Wikipedia etc.)
- Corpus analyser: compute corpus metrics (ngrams stats, Word2Vec semantics measures etc.)
- UI Admin + API: user and components management (manage component configuration, corpus storage and their analyzed metrics)
- End user UI: result consultations per user
