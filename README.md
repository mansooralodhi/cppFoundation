# cppFoundation

A collection of standalone C++ examples covering core language concepts, object-oriented programming, and the Standard Template Library.

This repository is intended for learning, teaching, and quick experimentation. Each example is small, focused, and designed to make an individual concept easy to locate and reuse.

## Topics

- **Basic operators**
  - Data types, `auto`, pointers, `sizeof`, `static`, ternary, and `union`
- **Procedural programming**
  - Function and operator overloads, pass-by-value/reference, pointers, and recursion
- **Dynamic memory allocation**
  - `new` and `delete`, dynamic arrays, and nested dynamic arrays
- **Generic programming**
  - Function and class templates, type parameters, and return types
- **Structural programming**
  - Structures, inheritance, nested structures, and references
- **Object-oriented programming**
  - Classes, constructors, inheritance, object instantiation, and operator overloads
- **Standard Template Library**
  - Vector sorting and element deletion

## Repository structure

```text
cppFoundation/
├── src/
│   ├── basic_operators/
│   ├── dynamic_memory_allocation/
│   ├── generic_programming/
│   ├── object_oriented_programming/
│   ├── procedural_programming/
│   ├── standard_template_library/
│   └── structure_programming/
└── notes/
```

Examples live under `src/`. The `notes/` directory contains supplementary C++ and VS Code notes.

## Prerequisites

- A C++ compiler with C++11 support or newer
- A terminal or IDE (for example, VS Code)

Common C++ compilers include:

- GCC (`g++`)
- Clang (`clang++`)
- Microsoft Visual C++ (`cl.exe`)

## Getting started

Clone the repository:

```bash
git clone https://github.com/mansooralodhi/cppFoundation.git
cd cppFoundation
```

Examples are independent and do not require a build system or third-party libraries. Compile and run one source file as follows.

### GCC or Clang

```bash
g++ -std=c++11 -Wall -Wextra src/procedural_programming/recursiveFactorial.cpp -o factorial
./factorial
```

On Windows PowerShell, run the generated executable as:

```powershell
.\factorial.exe
```

Replace the source path and output name with the example you want to run.

## VS Code

Open the repository in VS Code:

```bash
code .
```

Install a C/C++ extension and configure the compiler for your platform, then open a `.cpp` file and build or run it with your preferred task or terminal command.

## Finding an example

| Area | Location |
| --- | --- |
| Basic language operators | `src/basic_operators/` |
| Dynamic memory and arrays | `src/dynamic_memory_allocation/` |
| Templates and generic code | `src/generic_programming/` |
| Classes and OOP | `src/object_oriented_programming/` |
| Functions and procedural concepts | `src/procedural_programming/` |
| STL containers and algorithms | `src/standard_template_library/` |
| Structures and structural inheritance | `src/structure_programming/` |

## Reusing examples

The snippets are intentionally compact. To reuse an example:

1. Open its source file and identify the concept demonstrated.
2. Copy the relevant class, function, or section into your project.
3. Add required headers and namespace declarations.
4. Compile at the C++ standard used by your project.
5. Adapt identifiers and input/output for your application.

Keep the examples separate when learning or comparing concepts; some snippets demonstrate behavior or language features in isolation rather than as a complete application.

## Contributing

Contributions are welcome. Good additions include:

- A clear standalone example for a C++ concept
- A correction or improved explanation
- Consistent naming and formatting
- Notes that help new learners

When contributing:

1. Place standalone sources in the appropriate `src/` subdirectory.
2. Keep one primary concept per example.
3. Use meaningful filenames and avoid modifying unrelated examples.
4. Compile the source before submitting a change.

## License

No license has been specified for this repository. If you plan to reuse substantial portions outside personal study, please contact the repository owner or add a license through a project contribution.
