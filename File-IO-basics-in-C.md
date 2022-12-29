### Origin
1. File IO stands for File Input-Output.
2. For this, we first have to understand, what does **file** mean?
3. Files are simply a container that we use to store data in any computer.
4. For handling of these files we need File IO.

### Journey
1. File IO functions were provided in stdio.h header file.
2. IO functionality descends from a "portable I/O package" written by Mike Lesk at Bell Labs in the early 1970s.

### Features
Following are the **four major** features of file io-
1. Creating a file.
2. Opening an existing file.
3. **Reading** from a file or **writing** to a file.
4. Closing a file.

### Constraints
1. This functionality is very low level in C language.
2. We don't have any random access in files. If in case we need the data from the middle of some file.
3. Files are read as streams.
   1. Input stream or
   2. Output stream
4. These streams are meant to be read sequentially. So to read something from middle, one has to reach the mid sequentially and then read the required data.

### Alternative
1. C++ iostream library is one alternative but it is still somewhere dependent on stdio library.
2. SFIO library is an another alternative from AT&T Bell Laboratories. This library was introduced in 1991, aimed to avoid inconsistencies, unsafe practices and inefficiencies in the design of stdio.

### Outcome
We get several operations to use a file to store data in the most efficient way possible.