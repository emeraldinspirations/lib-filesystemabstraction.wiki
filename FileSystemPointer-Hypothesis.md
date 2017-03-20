**WHEREAS**, there currently is no known way to hook into the state-
change event of a file-system object, and

**WHEREAS**, an object representing a file-system object would then be
misleading, and

**WHEREAS**, mutable objects are incompatible with the projected future
of multi-core processors, and

**WHEREAS**, for both the purposes of testing and production it is not
necessary to have object representations of file-system objects outside
of the defined scope (ex. full parent tree), and

**WHEREAS**, the DirectoryIterator object (one of the objects this
project is abstracting) is the immutable representation of a directory,
and

**WHEREAS**, the need for the initial dependent project is to simply
reference a specific file-system object, therefore

**I BELIEVE THAT**, this project should change direction:

The Plan:
=========

**FileReferanceInterface**, An Interface containing a valid path to a
file (existing or not) and functions to manipulate said file

**MockFileReference**, An immutable object constructed with
MockFileSystem object, directing functions to said object

**FileReference**, An immutable object directing functions to file-
system

**DirectoryReferenceInterface**, An Interface containing a valid path
to a directory (existing or not) and functions to manipulate said file

**MockDirectoryReference**, An immutable object constructed with
MockFileSystem object, directing functions to said object

**DirectoryReference**, An immutable object directing functions to
file-system

**DirectoryIteratorInterface**, An interface containing a collection of
DirectoryReference and FileReferance objects for each file-system
object contained in the referenced directory at the time the Iterator
was created

**DirectoryIterator**, An immutable object (No mock is needed as there
are no functions that the iterator can do)

**DummyFileSystem**, A object containing a recursive associative array
of path/file-system objects, and a log of actions taken

The Goal:
=========

A versatile testing environment, and a more accurate representation of
the file system

How success will be measured:
=============================

**WHEN**, unit tests are written using interfaces in this project, and

**WHEN**, passing mock classes through the interfaces allows the unit
tests to accurately determine successful actions by the functions being
tested, and

**WHEN**, passing production classes through those same interfaces
results in the same changes to the file-system

Source: f38adb76c46585c2570798138665855341aecd3f