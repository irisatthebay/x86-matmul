# x86-64 Matrix Multiplication

A matrix multiplication program written entirely in **x86-64 Assembly (NASM)**. The project implements the classic triple-loop matrix multiplication algorithm while manually handling matrix storage, address calculations, integer I/O, and Linux system calls.

## Features

- Matrix multiplication from first principles
- Row-major matrix storage
- Manual address computation for matrix indexing
- Integer input and output routines
- Dynamic matrix dimensions at runtime
- Pure x86-64 Assembly (NASM)
- No external libraries or runtime dependencies

---

## Algorithm

The program multiplies two matrices using the conventional three-loop algorithm:

```c
for (int i = 0; i < m; i++) {
    for (int j = 0; j < q; j++) {
        long long sum = 0;

        for (int k = 0; k < n; k++) {
            sum += A[i][k] * B[k][j];
        }

        C[i][j] = sum;
    }
}
```

---

## Memory Layout

Matrices are stored in **row-major order**.

Example:

```
A =

1 2
3 4
```

is stored as

```
Address

+0   1
+8   2
+16  3
+24  4
```

The address of an element is computed as

```
offset = (row × columns + column) × sizeof(element)
```

where each element occupies **8 bytes** (`qword`).

---

## Building

Assemble the source:

```bash
nasm -f elf64 matrix.asm -o matrix.o
```

Link the executable:

```bash
ld matrix.o -o matrix
```

Run:

```bash
./matrix
```

> **Note**
>
> This project targets **Linux x86-64** and uses Linux system calls directly. It is intended to be assembled and executed on Linux or WSL.

---

## Input Format

The program expects:

```
m
n
p
q
```

followed by all elements of matrix **A**, then matrix **B**.

Example:

```
2
2
2
2
1
2
3
4
5
6
7
8
```

or equivalently

```
2 2 2 2 1 2 3 4 5 6 7 8
```

---

## Example

Input

```
A

1 2
3 4

B

5 6
7 8
```

Output

```
19 22
43 50
```

---

## Concepts Demonstrated

- x86-64 Assembly Programming
- Register Management
- Nested Loop Implementation
- Pointer Arithmetic
- Memory Address Calculation
- Row-Major Matrix Storage
- Integer Parsing
- Linux System Calls
- Basic Linear Algebra Implementation

---

## Future Improvements

- SIMD implementation using SSE/AVX
- Cache-blocked matrix multiplication
- Floating-point support
- Performance benchmarking
- Matrix allocation on the heap
- File-based input/output

---

## License

This project is released under the MIT License.
