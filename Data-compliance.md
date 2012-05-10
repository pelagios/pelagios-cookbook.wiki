# Data Compliance

Pelagios is a Digital Classics network which aims to interconnect scholarly resources from the domain of Ancient World
research through the places they refer to. In principle, any dataset that contains references to places in the ancient 
world can join the Pelagios data network. Some examples for this are:

* Text collections that include mentions of ancient places
* Image collections that depict ancient places in photographs, drawings or maps
* Database records that describe objects that are located at - or which originate from - an ancient place (e.g. archaeological finds)
* Any other piece of data that bears a relation to a particular ancient place

## How Can I Join the Pelagios Network of Data?

In order to connect your data to Pelagios, you need to expose the place references contained in your data in a common open data
format. This may involve different stages of data preparation, depending on whether your data is already available online, or whether
it already includes explict information about the places it relates to. At the end of this data preparation process, you need to have
achieved the following three steps:

1. Your data is __accessible over the Web__, with stable [URIs](http://de.wikipedia.org/wiki/Uniform_Resource_Identifier)
2. Place references in your data are __aligned with the Pleiades Gazetteer of the Ancient World__
3. Place references __are expressed in RDF__, according to the Pelagios recommendations

### 1. Making Data Accessible Over the Web

It is important to note that Pelagios __will not hold any of your data__ (or copies of it). It only holds the place
references (plus, optionally, a minimum of metadata about each piece of data referencing a place). In order to be of
any use to Pelagios users, your data therefore needs to be accessible online, with stable URIs Pelagios can link to. 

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
already gone through the alignment process and documented their experiences on our project blog. You can find a list of
these blog posts (including brief descriptions of the characteristics of the respective datasets) [here](Aligning-Data-with-Pleiades:-Real-World-Examples).

#### Arachne

* Download via: http://arachne.uni-koeln.de/drupal/node/235#arachnePelagiosCooperation (sub "Pelagios Arachne cooperation Results")
* Process description: "[Creating the Pleiades to Arachne annotation](http://pelagios-project.blogspot.co.uk/2011/07/creating-pleiades-to-arachne-annotation.html)" and "[An Update for the Arachne-Pleiades annotations](http://pelagios-project.blogspot.co.uk/2011/08/update-for-arachne-pleiades-annotations.html)".

#### CLAROS

* RDF (content negotion): http://data.clarosnet.org/graph/http://data.clarosnet.org/graph/pelagios

#### Google Ancient Places

* Download via: http://googleancientplaces.wordpress.com/project-data/
* Process description: "[Pleiades+ : adapting the ancient world gazetteer for GAP](http://googleancientplaces.wordpress.com/2011/01/24/pleiades-adapting-the-ancient-world-gazetteer-for-gap-%E2%80%93-by-leif-isaksen/)", "[Some progress on geo-resolution](http://googleancientplaces.wordpress.com/2011/02/14/some-progress-on-geo-resolution/)", and "[Matching lexicons to gazetteers](http://googleancientplaces.wordpress.com/2011/04/18/matching-lexicons-to-gazetteers/)".

#### Nomisma

* RDF XML: http://nomisma.org/nomisma.org.pelagios.rdf
* Process description: "[Nomisma.org Annotations](http://pelagios-project.blogspot.co.uk/2011/05/nomismaorg-annotations.html)" and "[Adding more Nomisma Annotations to Pelagios: Direct links to Hoards](http://pelagios-project.blogspot.co.uk/2011/10/adding-more-nomisma-annotations-to.html)"

#### Perseus

* Download via: http://www.perseus.tufts.edu/hopper/opensource/download#annotations (sub "Pleiades Ancient Places geospacial datasets")
* Process description: "[Perseus and Pelagios](http://pelagios-project.blogspot.co.uk/2011/11/perseus-and-pelagios.html)".

#### SPQR

* Heidelberger Gesamtverzeichnis der griechischen Papyrusurkunden Aegyptens (HGV) - download TAR+gzip (XML RDF, one file per annotation): http://spqr.cerch.kcl.ac.uk/wp-uploads/2011/10/hgv.tar.gz
* Inscriptions of Aphrodisias and Inscriptions of Roman Tripolitania - download tar+gzip (XML RDF, one file per annotation): http://spqr.cerch.kcl.ac.uk/wp-uploads/2011/10/iAphIRT_RDF.tar.gz
* Process description: "[SPQR triples - inscriptions and papyri](http://pelagios-project.blogspot.co.uk/2011/11/spqr-triples-inscriptions-and-papyri.html)".

### 3. Publishing as RDF

Once you have a working process that matches your place references to Pleiades, you need to export them into a common open
data format. By publishing them online, you enable Pelagios to pick them up and include them into the API. There are _conceptual_
as well as _technical_ aspects to consider in this regard:

From a conceptual point of view, you need to familiarize yourself with the "mental model" behind the Pelagios network of data, which
consists of _Places_, _Place References_ and _Datasets_:

* __Places__: As far as Pelagios is concerned, a Place is an entity represented in the Gazetteer, uniquely identified by a URI.

* __Place References__: A place reference is simply a statement that expresses the fact that a particular piece of data (i.e. a segment of 
text in your text collection, an image in your collection of digitzed photographs, a record in your archaeological object database,
etc.) bears some kind of relation to a particular place. I.e. it is a nothing else than a link between a Place URI, and a URI to your data. 

* __Datasets__: Pelagios organizes place references into so-called _Datasets_. Datasets are containers that organize Place References
into logical groups, and which carry additional metadata such as a title, a description, or license information. In the most basic case,
you may define a single dataset which holds all your Place References. However it may also make sense to structure your dataset into subsets,
e.g. for different parts of your collection, or according to other logical criteria.

From a technical point of view, there are a small number of mandatory requirements you must follow, and several optional ones you may
wish to consider in order to make your data more useful to users.

__Mandatory Requirements:__

* Pelagios follows the [Linked Data principles](http://www.w3.org/DesignIssues/LinkedData.html), that means that the core data
  model you must use to make your data Pelagios compliant is [RDF](http://www.w3.org/RDF/).

* Pelagios uses the concept of __Annotations__ to model Place References. This should underline to the fact that a reference to the 
  place shouldn't be considered certain, but rather a statement is being made about some kind of relation between the data and the place.
  Technically, we express Place References with the [Open Annotation Collaboration](http://www.openannotation.org/spec/beta/)
  RDF model. Detailed documentation and Pelagios-specific examples for using OAC for Place References is [here](Expressing-Place-References-with-OAC).

* In order to express Dataset metadata (including dataset partitions), Pelagios uses [VoID - the Vocabulary of Interlinked
  Datasets](http://www.w3.org/TR/void/). Detailed documentation and Pelagios-specific examples for using VoID is [here](Adding-Dataset-Metadata-with-VoID).

__Optional Additions__

* [...Labeling...]

* [...Dataset subdivisions?...]

* [...Typing (work in progress?)...]


## Data Examples

[...]

## Tools (Work in Progress...)

[...]


