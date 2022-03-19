# Wikidata Free and Open Knowledge Base
![image](https://user-images.githubusercontent.com/60520606/159121988-f3da3935-da28-4694-b3fb-04ce23c77e39.png)

## Useful Resources:

* [Official Wikidata Link](https://www.wikidata.org/wiki/Wikidata:Main_Page)
* [Video on The Basics of Wikidata](https://www.youtube.com/watch?v=ERICpqHH7Nw)


## Introduction

Wikidata is a free, collaborative, multilingual, secondary database, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and to anyone in the world.

* Free
* Collaborative
* Multilingual
* A secondary database
* Collecting structured data
* Support for Wikimedia wikis
* Anyone in the world

Wikidata is **a free and open knowledge base** that _can be read and edited_ by both **humans and machines**.
Wikidata acts as **central storage** for the structured data of its Wikimedia sister projects including _Wikipedia, Wikivoyage, Wiktionary, Wikisource,_ and others.

Wikidata also provides support to many other sites and services beyond just Wikimedia projects! The content of Wikidata is available under a free license, exported using standard formats, and can be interlinked to other open data sets on the linked data web.


## Basics

Wikidata helps to understand about Wiki and useful to be inspired how to edit Wiki pages for this project too.
It is a free and collaborative space, so people and machines contribute on it.
Wikidata allows to see in different languages and it can be reached by all people over the world.
It is very good property to have there Structured Data.

## Tools

There are some tools in this page [Wikidata tools](https://www.wikidata.org/wiki/Wikidata:Tools) to explore and work with Wikidata properly.

### Edit Items
* Especially to label and move some issues, ther are many tools given here.
### Query Data
* There are many tools given there to query data. On the other side, there is a query service of Wikidata which is given below.
* Query Service is a querying page to find matching results. If you don't want to write a query, you can use builder button.
### Enhance User Interface
* For the new items, common properties, consistencies, and differences, there are many more tools given here.
### Visualize Data
* The tools here are for maps, browsing, graphs, tables, timelines, trees, and such that visualizations.
* For example, Wikidata Visualization API can be used with a query again.
### List of Properties
* Some beneficial additions can be found here.
* For example, one source for citation is given for many types of references.
### Lexicographical Data
* Language based directions can be found here.
* For example, DerDieDas page is given for performing some games on the German language.
### For Programmers
* Some programming aims can be solved by these tools.
* [Wikirepo](https://github.com/andrewtavis/wikirepo)seems very useful.
### Non Wikidata
* There are just four tools here.
* For example, Telegram bot is for detecting usage of Wikidata items.
## Project Analysis
* One example Wikiproject analysis is done here. The project is Hospitals.
* Especially Queries part of it is found beneficial and it is tried in the querying part mentioned above.
* This type of projects makes people inspired to develop some more useful ones.
* Because it is for ontology related project, it is an essential one.
## Example Query
* An example query used in wikidata query service is given here. It lists all wikipedia sites.
`SELECT ?item ?itemLabel ?website WHERE { #?item wdt:P31 wd:Q10876391. ?item wdt:P856 ?website. ?website wikibase:wikiGroup "wikipedia". SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". } }`
## How to Make Search Wikidata on Python or Java
* About the development issues, useful tool is given above.
On the other side, here is an addition for qwikidata.
It includes classes to reach wikidata entities as a Python package.

