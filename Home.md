# Supercluster.KDTree
This is a [KD-Tree](https://en.wikipedia.org/wiki/K-d_tree) written completely in C#.  This project originally 
started as a fork of the KD-Tree Written by [CodeandCats](https://github.com/codeandcats), however, the 
structure and intention of this project has changed drastically from its origin. 

## When to use a KDTree
KD-Trees are a type of data structure that can greatly improve the performance of nearest neighbor searches. By "greatly improve" I mean *way* faster than a linear search (iterating through every point, one by one). **This is only true if you have a sufficient amount of data**. 

The amount of data you need for a KDTree to be useful depends on the *dimensionality* of your data* of your data. 
The [wikipedia article on KDTrees](https://en.wikipedia.org/wiki/K-d_tree#High-dimensional_data) states "As a general rule, if the dimensionality is k, the number of points in the data, N, should be N >> 2^k." (The double ">" means much greater than.)

**If you violate this rule then KDTree search performance degrades into linear search performance**. In practice, a malformed KDTree may perform worse than a linear search as modern processors have various tricks to speed up iteration through arrays such as [automatic vectorization](https://en.wikipedia.org/wiki/Automatic_vectorization), [branch prediction](http://stackoverflow.com/questions/11227809/why-is-processing-a-sorted-array-faster-than-an-unsorted-array) and [loop exchanging](http://stackoverflow.com/questions/11276291/why-cant-or-doesnt-the-compiler-optimize-a-predictable-addition-loop-into-a/11276462).

## "But my data has like, 5000 dimensions! Help!"
If your data has many dimensions, and you need to perform nearest neighbor searches quickly, then you should probably look into to a data structure which allows [approximate nearest neighbor searches](https://en.wikipedia.org/wiki/Nearest_neighbor_search#Approximate_nearest_neighbor). These methods are usually produce the true nearest neighbor roughly more than 70% of the time and are usually much faster than a linear search. As a last piece of advice, a KDTree is a serial data structure (i.e., it is not parallelized). Linear searches can easily be made parallel for a quick performance boost.  

**Documentation and Tutorials**:
*  MSDN Style Documentation: http://mathferret1013.github.io/Supercluster.KDTree
*  Nuget Package: `Install-Package Supercluster.KDTree`