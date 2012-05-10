# Data Compliance

Pelagios is a Digital Classics network which aims to interconnect scholarly resources from the domain of Ancient World 
research through the places they refer to. In principle, any dataset that contains references to places can join the Pelagios
data network. Some examples for this are 

* Text collections that include mentions of places in text
* Image collections that depict places in photographs, drawings or maps
* Database records that describe objects that are located at - or which originate from - a place (e.g. archaeological finds)
* Any other piece of data that bears a relation to a particular place

## How Can I Join the Pelagios Network of Data

In order to connect your data to Pelagios, you need to expose the place references contained in your data in a common open data
format. This may involve different stages of data preparation, depending on if - and how - your data already includes explict
information about the places it relates to. At the end of this data preparation process, you need to have
achieved the following three steps:

1. Your data is __accessible over the Web__, with stable URIs
2. Place references in your data are __aligned with our central Gazetteer__
3. Place references __are expressed in RDF__, according to the Pelagios recommendations

### 1. Making Data Accessible Over the Web

It is important to note that Pelagios __will not hold any of your data__ (or copies of it). It only holds the place
references (plus, optionally, a minimum of metadata about each piece of data referencing a place). In order to be of
any use to Pelagios users, your data therefore needs to be accessible online, with stable URLs Pelagios can link to. 

### 2. Aligning Data With Pleiades 

The key behind connectivity in Pelagios - and the reason why it is a network, not just a list of links - is the alignment
of the  place references to a common place directory: the [Pleiades Gazetteer](http://pleiades.stoa.org). By expressing
each place reference in Pelagios in the form of a Pleiades link, the otherwise disjoint datasets are joined up to an 
interconnected graph, with Pleiades as the central backbone.

Potentially, the alignment with Pleiades will be the most complex step in your data preparation process. A typical scenario 
involves the development of scripts that match place names occuring in your data to the names and synonyms recorded in 
Pleiades and/or [Pleiades+](Pleiades--"Plus"), possibly followed by disambiguation based on coordinates (in case your data 
includes them), and maybe even manual inspection (if the size of your dataset doesn't make this impractical or unfeasible).

In practice, however, the process will depend a lot on the type of data you are dealing with, and may even be specific to your
unique case. Likely the best way to get started is therefore to learn from the examples of our existing partners, who have 
already gone through the alignment process and documented their experiences on our project blog:

#### Arachne

* Download via: http://arachne.uni-koeln.de/drupal/node/235#arachnePelagiosCooperation (sub "Pelagios Arachne cooperation Results")

#### CLAROS

* RDF (content negotion): http://data.clarosnet.org/graph/http://data.clarosnet.org/graph/pelagios

#### Google Ancient Places

* Download via: http://googleancientplaces.wordpress.com/project-data/

#### Nomisma

* RDF XML: http://nomisma.org/nomisma.org.pelagios.rdf

#### Perseus

* Download via: http://www.perseus.tufts.edu/hopper/opensource/download#annotations (sub "Pleiades Ancient Places geospacial datasets")

#### SPQR

* Heidelberger Gesamtverzeichnis der griechischen Papyrusurkunden Aegyptens (HGV) - download TAR+gzip (XML RDF, one file per annotation): http://spqr.cerch.kcl.ac.uk/wp-uploads/2011/10/hgv.tar.gz
* Inscriptions of Aphrodisias and Inscriptions of Roman Tripolitania - download tar+gzip (XML RDF, one file per annotation): http://spqr.cerch.kcl.ac.uk/wp-uploads/2011/10/iAphIRT_RDF.tar.gz

### 3. Publishing as RDF

Once you have a working process that matches your place references to Pleiades, you need to export them into a common open
data format. There are _conceptual_ as well as _technical_ aspects to consider in this regard:

From a conceptual point of view, you need to familiarize yourself with the "mental model" behind the Pelagios network of data:

* __Place references__: In Pelagios, a place reference is simply a statement that expresses the fact that a particular piece
of data (i.e. a segment of text in your text collection, an image in your collection of digitzed photographs, a record in your
archaeological object database, etc.) bears some kind of relation to a particular place. I.e. it is a nothing else than a link
between a URI in Pleiades and the URI to your data. 

Pelagios organizes place references into so-called _datasets_. references: statements that Datasets may also be structured into subsets, and carry additional metadata such as a title, a description, or license information. It is important to note that PELAGIOS datasets do not hold the data itself (or copies of it). They only consist of the place references plus (optionally) a minimum of metadata about the data related to the place.



By publishing them online, you enable Pelagios to pick them up and include them into the API.



 Regarding the format,
there are a small number of mandatory requirements you must follow, and several optional ones you may wish to consider in order
to make your data more useful to users.

__Mandatory Requirements:__

* Pelagios follows the [Linked Data principles](http://www.w3.org/DesignIssues/LinkedData.html), that means that the core data
  model you must use to make your data Pelagios compliant is [RDF](http://www.w3.org/RDF/).

* 

[...]


statements that express the fact that a particular piece of data (e.g. a record in an archaeological object database, a segment of text in an online book archive, an image in a collection of digitzed photographs, etc.) bears some kind of relation to a particular place. Datasets may also be structured into subsets, and carry additional metadata such as a title, a description, or license information. It is important to note that PELAGIOS datasets do not hold the data itself (or copies of it). They only consist of the place references plus (optionally) a minimum of metadata about the data related to the place.

## Data Examples

[...]

## Tools (Work in Progress...)

[...]




