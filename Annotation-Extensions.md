## Time

[E-Mail Snippet]
Timestamps should reflect the time/era/epoch of the annotated item. I'd imagine that users could then search for e.g. "archeological finds, Delos, 300-100BC" - something like that :-) I guess this should be easy for most of our partners, as some sort of date will usually be in their databases already (thinking of Ure, Arachne, etc.) It should also be easy for Pelagios 3 content, as we'll usually have a good date for each map/EGD we're working with. Fallbacks can be dates for entire datasets (e.g. Meketre deals with a certain period of Egyptian history) or no dates at all, in which case we can add the data to the search results irrespective of the search query (noting that this is undated data, etc.)

## Topology (if that's a suitable name?)

Proposal: we start simple, by allowing each annotation to provide a list of nearest neighbours. E.g. something like ``hasNext``/``hasPrevious`` could be used to denote the sequence of place references in text. In the case of maps (or any image?) we could use something like ``hasNeighbour`` (as an "undirected superclass" of hasNext/Prev) to establish a "topology network" of how place references/toponyms are arranged on the map/image.