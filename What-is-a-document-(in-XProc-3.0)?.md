## Henry S. Thompson
## 8 Feb 2017
## Copyright © 2016 Henry S. Thompson CC-BY-SA

1. What was true in 1.0?

* Pipes carried (XDM) XML document nodes
* Variables/options/parameters carried strings
* The XPath context for language-level XPath evaluation was always a document node or absent (?)

2. What do we want for 3.0?

pipe contents

 Metadata (including type?) plus data: 

 * XDM items
 * JSon arrays/maps/scalars?
 * Blobs
 * Other native objects (text?)
 * Casting of pipe-content to other types?
 * Is it possible to create (non-XDM) pipe-content? If so, how?

variables/options

 data: 

 * XDM items
 * JSon arrays/maps/scalars?
 * Blobs
 * [Whatever we decide for pipe-content]
 * May depend on choices about (other) expression language(s)

XPath context

 Something that works: XDM for XDM, JSon for JSon, for blobs: 

 * Nothing (empty sequence)
 * A bomb (touching it causes an error)
 * In at least some cases, a coercion (to string, to hex-encoded, ...)
 * A handle (how different from a bomb?)(how different from the thing itself)(a function?)
 * An empty XDM document node

metadata key

 We need something to use in return for which you can get the metadata associated with an input 'document'... 

metadata itself

 Map? 

document type

 * Do we need document-type()?
 * Or is it a privileged entry in the metadata map?
 * What is its relation to the Content-type or other HTTP headers if there were such in its history?

metadata trajectory

 What happens to metadata across steps?
