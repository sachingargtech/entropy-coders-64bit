# 64 Bit Entropy Coders

C++ and Java implementations of 64-bit Arithmetic Coder and Range Coder for
entropy coding, by Sachin Garg.

Range Coder and Arithmetic Coder are very popular algorithms used for entropy 
coding in compression algorithms.

The C++ code includes range coder based upon the carry-less implementation 
by Dmitry Subbotin, and arithmetic coder based upon Mark Nelson's DDJ code.
Both are modified to use 64-bit variables for improved performance. 32-bit
reference implementations are also included.

The Java code is based upon the carry-less range coder implementation by 
Dmitry Subbotin, adapted for Java's lack on unsigned variables, and modified 
to use 64-bit variables for improved performance. Code implements a generic 
range coder and decoder, along with a byte stream order-zero model 
implemented as subclasses of Java's I/O streams.

## Articles

- [64-bit entropy coding article](https://sachingarg.com/compression/entropy_coding/64bit/)
- [Java range coder article](https://sachingarg.com/compression/entropy_coding/java_range_coder/)

## License

See [LICENSE](LICENSE).
