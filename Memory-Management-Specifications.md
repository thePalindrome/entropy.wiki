# Memory Management Specifications.

## Function:

The memory management should be able to perform the following tasks:

* Allocate memory.
* Deallocate memory.
* Defragmantize/Garbage collect. (Basically closing the gaps in memory when you deallocate a page).
* Swap pages. Swapping one page with another (handy for buffering).
* Clear. Zero-ing out a specified page.

## Specifications:

* All pages are 512 words in size. Note that this is equal to the amount of words on a sector, on a floppy. Meaning that exchanging data between the two will be easy.
* The memory manager keeps track of a list of 128 words, one for each sector, that stores the next sector of the process the sector belongs to. This list is called page_header_start . 0xffff means end of process and 0x0000 means unallocated.
* The memory manager keeps track of a list of 64 words, one for each process, that stores the first sector of that process. This list is called process_first_pages_start . 0xffff means end of process and 0x0000 means unallocated. This means no more than 64 processes are supported.
* The memory uses a variable called [current_process] which is currently located in the memory manager. It should be updated by a process manager so the memory manager knows which process to assign the memory to.