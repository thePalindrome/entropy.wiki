# Memory Management Specifications.

## Function:

The memory management should be able to perform the following tasks:

* Allocate memory.
* Deallocate memory.
* Defragmantize/Garbage collect. (Basically closing the gaps in memory when you deallocate a page).
* Swap pages. Swapping one page with another (handy for buffering).
* Clear. Zero-ing out a specified page.

## Specifications:

* All pages are 512 words in size. Note that this is equal to the amount of words on a sector, on a floopy. Meaning that exchanging data between the two will be easy.