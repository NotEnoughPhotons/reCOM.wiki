# Introduction
The Zipper Archive - or ZAR format - is a format developed by Zipper Interactive that embodies a folder-like hierarchy. The format has its origins dating all the way back to the late 1990's, which was named "ZBD".

Folders are given names by the use of a string table. Folders can contain other folders, which may also contain data.

To access the directories, a Zipper reader (or "zrdr") has to index the table and look through all directories to find the path that has a matching name. Once found, you are given the path to that directory.