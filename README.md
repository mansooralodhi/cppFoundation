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

## Prerequisites

Install a C++ compiler with C++11 support or newer and Visual Studio Code.

### Windows

1. Download and install [MinGW-w64](https://www.mingw-w64.org/downloads/) or [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022).
2. During installation, include C++ compiler tools such as `g++` or `cl.exe`.
3. Add the compiler's `bin` directory to the Windows `PATH` environment variable.
4. Open a new terminal and verify the installation:

```powershell
g++ --version
```

If you use Visual Studio Build Tools, open **Developer Command Prompt for VS** and verify:

```powershell
cl
```

### macOS

Install Xcode Command Line Tools:

```bash
xcode-select --install
```

Verify the compiler:

```bash
clang++ --version
```

### Linux

Install the compiler with your distribution's package manager. For Debian or Ubuntu:

```bash
sudo apt update
sudo apt install g++ build-essential
```

Verify the compiler:

```bash
g++ --version
```

Download and install [Visual Studio Code](https://code.visualstudio.com/) for Windows, macOS, or Linux.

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

1. Install the [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) from the Visual Studio Code Marketplace.
2. Open the repository in VS Code:

   ```bash
   code .
   ```

3. Open the `.cpp` file you want to run.
4. Select the compiler by opening the Command Palette with `Ctrl+Shift+P`, searching for **C/C++: Select IntelliSense Configuration**, and choosing the installed compiler.
5. Build and run the active file using one of these methods:
   - Open the terminal and run `g++ -std=c++11 file.cpp -o app`, then execute `./app` or `.\app.exe`.
   - In the VS Code menu, select **Run > Add Configuration** and choose **C++ (GDB/LLDB)** or **C++ (Windows)**.
   - After the launch configuration is created, select **Run > Start Debugging** or press `F5`.

The C/C++ extension may create `.vscode/tasks.json` and `.vscode/launch.json` files when you configure build and debug tasks. Replace `file.cpp` and `app` with the source file and executable name you use.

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
