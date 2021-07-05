### Introduction

The aim of Corpus Variation History project is to provide services allowing to study the variation of the content of a text corpus over time.

A corpus is modified over time in different ways: add text, remove text, modify existing text.

Corpus analyzers allow to compute metrics representing a corpus at a certain point in time. 

The software is composed of distributed components implementing services such as:
- retrieve corpus content (from external sources like Twitter, Wikipedia etc.)
- compute corpus metrics (ngrams stats, Word2Vec semantics measures etc.)
- user and components management (manage component configuration, corpus storage and their analyzed metrics)
- end user UI (result consultations per user)

### Software architecture

[[https://github.com/gfoo/covary/blob/main/docs/architecture.png|alt=Distributed services]]
  
Distributed components:

