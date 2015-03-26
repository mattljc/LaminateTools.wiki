# XML Specification

For an introduction to what XML is and how to use it see [this tutorial](http://www.w3schools.com/xml/).

TL;DR XML is a simple means of writing documents that a human can understand, while still being simple to parse for a machine. 

A user can interact with LaminateTools in two ways:
* Write python scripts containing all the necessary objects to run an analysis. This is the most flexible way to use LaminateTools, especially in optimization mode. It is expected that a user doing this understands enough python to be able to modify the provided examples.
* Use XML documents to be read into LaminateTools. The results are generated and then written back into the same XML file. This interface is the only one available to people using the standalone `.exe` and `.app` files.
* *A GUI is planned but is almost certainly a long way off for now.*

Each module uses its own format although many of the tags, such as `<material ... \>` are reused. In all cases the root tag specifies which module to use.

## LaminateTools-Constants
Root | `<constants ...> </constants>`
Options | `type`

## LaminateTools-Strength

## LaminateTools-Optimize