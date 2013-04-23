Random thoughts and notes on annotation typing...

* Ancient History Encyclopedia uses (Image) and (Article) designations in (freetext) titles
* How to deal with types for __annotations__ ("What's the type of relation the annotation expresses - 
  _findspot_, _depicts_, _attestsTo_ etc.), types for __annotated items__ ("Map", "Coin"), __media types__
  ("Image", "Text", "Webpage", ...) - and what are the vocabs we can re-use?
* The annotation type affects our OA interop. AFAIK there is now a typing recommendation baked into
  OA we can look at. But probably we'll want to put our use case forward on the OA mailing list in due
  time, anyway.
* The typing of the annotation target is probably less of an issue as far as OA is concerned. Can the
  annotation target have multiple types? (I assume the answer is yes.) 
* How to deal with 'Gazetteer alignment' annotations, ie. annotations that relate places in Pleiades
  with places (rather than related content!) in other datasets (AWMC, RFO, ...). Omnes Viae also does this, 
  but, e.g. relates places with mentions on the Tabula Peutingeriana. Interesting mixed case of
  Pleiades->Image, Pleiades->custom Gazetteer mapping? Would be interesting to use this as an example?
* Could we start with introducing dataset-level typing at first?

     [E-Mail snippet] E.g. in the "Rome" case, you'd have a list of "images", "articles",
     "archeology" etc. at the top level. In the level below, though, you'd still have the 
     same long list of annotations. Being able to type the annotations, though, would allow
     for more fine-grained filtering at the lower levels as well. That said: of course nothing
     speaks against allowing people to set type info for the  entire dataset, if it only 
     contains annotations of the same type.

* Question: what would be a good granularity? What would be useful "dimensions"? (Example: In Open Context, we're often dealing with images of coins. Apparently, the info that it's about "Coins" might be more interesting than "Images" (?) although both properties are, in a sense, orthogonal...)

__TODO__ records occurences of "freetext type info" as a starting point for a vocab

* Image, Article --> used by Ancient History Encyclopedia (see [Athens examples](http://pelagios.dme.ait.ac.at/api/datasets/f0a77f552ebf997b0260e989d510043e/annotations?forPlace=http://pleiades.stoa.org/places/579885))
    