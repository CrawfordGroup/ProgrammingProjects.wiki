1) This notation works because the integers in the array occupy consecutive memory locations.

2) In fact, there are two types of memory available to your program: the “stack” and the “heap”. The former is used for all data, instructions, etc. allocated at compile-time (static); the latter is for memory allocated at run time (dynamic).

3) The sizeof() function returns the number of bytes associated with a given [data type](https://github.com/CrawfordGroup/ProgrammingProjects/wiki/Data-Types-and-Variables). See the section on data types for more information.

4) Technically, the malloc() function takes as an argument a value of type “size_t”, which can generally be thought of as a “byte”.

5) Note that the Fortran programming language stores matrices “column-wise”, such that consecutive memory locations follow along the matrix columns.