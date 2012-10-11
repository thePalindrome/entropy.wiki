# Filesystem

## Function

The function of the filesystem is to provide a structure for each program, library or other file that is stored or loaded into RAM. It specifies things like the program/library/file name.

## Specifications

Every page is 512 words in size. There are a total of ? pages. (? = unknown since the size of the kernel is unknown at this moment). 

## FAT table

Contains one-word references to next cluster of a file or 0xFFFF if EOF. It's located on the floppy in a sector specified in floppy FAT header. 

## Further reference:

https://gist.github.com/2782945

(I do not know if we use the above system exactly as mentioned there, if we do, please remove this comment and add that specification to this page, thanks -M52).