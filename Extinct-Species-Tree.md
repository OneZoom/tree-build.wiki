### TL;DR

- Try the new Extinct tree at https://www.onezoom.org/extinct/life/.
- Please report any issues or share suggestions on https://github.com/OneZoom/tree-build/issues/new. If you don't have a GitHub account, you can email david.ebbo@gmail.com (but public discussion is preferred).

### Motivation

The main OneZoom tree (https://www.onezoom.org/life/) is focused on living species. This project aims to build a similar tree for extinct species. It is still in an early form, and the goal is to get some initial feedback.

At this point, the tree only includes the amniotes clade. In terms of living species, that includes mammals, reptiles and birds (but not amphibians). When you factor in extinct species, amniotes include [dinosaurs](https://www.onezoom.org/extinct/life/@Dinosauria=90215), [pterosaurs](https://www.onezoom.org/extinct/life/@Pterosauria=5294683), [ichthyosaurs](https://www.onezoom.org/extinct/life/@Ichthyosauria=5294570), early mammals, and many other things. Limiting to amniotes was a scoping decision, to have a starting point. If the project is deemed interesting, it could expand to amphibians, fish, sharks and more.

Within the amniotes clade, the tree is far from complete, and there is quite a bit of work left to expand certain branches.

### A tree based entirely on Wikipedia

The main OneZoom tree is primarily based on [Open Tree of Life](https://tree.opentreeoflife.org/) data. For extinct species, that is not a viable option, as those species are almost always excluded from the Open Tree of Life synthetic tree. See for example the [smilodon entry](https://tree.opentreeoflife.org/opentree/argus/ottol@4117904/Smilodon) (a.k.a. "saber-toothed tiger"), which is marked as *incertae sedis* (of uncertain placement), and hence excluded.

Wikipedia offers a good alternative data source, as it includes many cladograms for extinct taxa. For example, [this page](https://en.wikipedia.org/wiki/Machairodontinae#Phylogeny) has a rich cladogram that includes the smilodon and many of its relatives. Above it, it links to scientific papers from which this cladogram was derived, so we do have a link to scientific sources.

Tip: [this page](https://gist.github.com/davidebbo/ce6b80e65e9206c09bd82ba6597fef81) can help you map any node in the extinct tree back to its source.

But how much can we trust this data, given that anyone can edit Wikipedia pages? Certainly, the data is less trustworthy than if we were to get it directly from the scientific papers. So why don't we just do that instead? The challenge is that scientists rarely publish their trees in a machine readable way. Instead, they typically exist in image forms, with widely varying formatting that makes them hard to consume directly (and AI is not quite ready to solve this, though it will!). Instead, we are relying on having users manually turn those trees into Wikipedia cladograms, which are then a lot easier to process in an automated way. And overall, the data on Wikipedia appears to be fairly good. This approach should be viewed as a best effort in the absence of more 'official' trees.

Each Wikipedia cladogram contains just a small piece of the overall tree. In order to obtain a more complete tree, we need to stitch many of those together. This is a challenge in itself, because trees from different pages come from different studies that are often not in agreement. If we're not careful, we can end up having the same taxa multiple times in the tree, which would be quite bad. So we often need to tweak things in order to obtain a consistent whole.

In addition, a given Wikipedia page often lists multiple alternate trees for the same clade. e.g. [this page](https://en.wikipedia.org/wiki/Titanosauria) lists 7 alternatives for Titanosauria, each coming from a different study. When we stitch things together, we need to make choices on which tree to take. Whenever possible, we favor trees that come from more recent scientific studies, but this can be somewhat of an arbitrary decision.

### Why not combine the extant and extinct trees into a unified tree?

Conceptually, it is certainly possible to have a single tree that has both extant (a.k.a. living) and extinct species. Doing this may eventually make sense, but at this point, there are a number of reasons that we chose not to do that.

The first is that we're dealing with a different level of data quality, as discussed above. We trust our extant data more than we trust our extinct data. So merging them together gives an unclear message about the overall data quality.

Another challenge is that including extinct species can make the tree significantly more complex to navigate for users who only want to look at extant species. As an example, in the main tree, the mammals node is a direct child of the amniotes node (see [here](https://www.onezoom.org/life/@Mammalia=244265)). But in the extinct tree, there are 8 intermediate nodes between the two: `Amniotes->Synapsida->Sphenacodontia->Therapsida->Cynodonts->Epicynodontia->Eucynodontia->Probainognathia->Mammaliaformes->Mammals`.

Conceivably, we could add some UI magic which filters the tree into 'only extant' and 'only extinct' modes, and hides all unwanted trees. But that would involve a fairly significant change to the OneZoom UI layer, which we're not ready for at this point.

It is worth noting that the extinct tree does contain a selection of extant taxa, to help the user understand where they fit relative to extinct species. For instance, it includes nodes for [modern birds](https://www.onezoom.org/extinct/life/@Aves=81461). Most people know that birds are dinosaurs, but seeing exactly where they fit in the dinosaur tree helps deepen that knowledge.

### Known issues

- **Tree completeness**: the tree is incomplete, and you may find entire missing clades. Please do open issues, preferably with links to Wikipedia pages that have cladograms for those.
- **Poor image crops**: if the Wikipedia image has a very elongated shape, it is hard to find a proper crop. We use the Azure AI Vision service to automatically get crops, but it doesn't always do a great job.
- **Leaf inconsistency**: leaves are a mix of species, genera and high level clades, and this needs more consistency.