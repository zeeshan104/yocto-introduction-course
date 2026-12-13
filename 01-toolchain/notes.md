# Homework 01 — Toolchain Installation and Git Submission

## 1. Download and Install the Cross-Compilation Toolchain

The cross-compilation toolchain used for this assignment is the Bootlin AArch64 toolchain.

### 1.1 Download the toolchain

```bash
wget https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz
```

### 1.2 Extract the toolchain

```bash
tar -xvf aarch64--glibc--stable-2026.08-1.tar.xz
```

Remove the downloaded archive:

```bash
rm aarch64--glibc--stable-2026.08-1.tar.xz
```

### 1.3 Add the toolchain to PATH

```bash
export PATH=$HOME/aarch64--glibc--stable-2026.08-1/bin:$PATH
```

### 1.4 Verify the installation

```bash
aarch64-linux-gcc --version
```

The compiler is provided by the Bootlin AArch64 toolchain and targets 64-bit ARM Linux.

---

## 2. Fork and Clone the Course Repository

### 2.1 Fork the original repository

Original repository: https://github.com/iomico/yocto-introduction-course

My fork: https://github.com/zeeshan104/yocto-introduction-course

### 2.2 Clone my fork

```bash
git clone https://github.com/zeeshan104/yocto-introduction-course.git
cd yocto-introduction-course
```

### 2.3 Add the original repository as upstream

```bash
git remote add upstream https://github.com/iomico/yocto-introduction-course.git
```

Verify the remotes:

```bash
git remote -v
```

- `origin` points to my personal fork.
- `upstream` points to the original course repository.

---

## 3. Create a Homework Branch

Fetch the latest remote references:

```bash
git fetch origin
git fetch upstream
```

Switch to the main branch and update it:

```bash
git switch main
git pull origin main
```

Create and switch to the dedicated homework branch:

```bash
git switch -c hw01-toolchain
```

---

## 4. Organize the Assignment

Create the required submission directory:

```bash
mkdir -p 01-toolchain
```

Place the assignment deliverables and this `notes.md` file inside the directory.

Expected repository structure:

```text
yocto-introduction-course/
├── README.md
└── 01-toolchain/
    ├── main.c
    ├── message.c
    ├── message.h
    ├── Makefile
    ├── hello
    ├── libmessage.so
    ├── build.log
    └── notes.md
```

---

## 5. Cross-Compilation Build

### 5.1 Configure the cross-compiler

Set the cross-compilation prefix:

```bash
export CROSS_COMPILE=aarch64-linux-
```

If the toolchain's `bin` directory is not already in PATH, add it:

```bash
export PATH=$HOME/aarch64--glibc--stable-2026.08-1/bin:$PATH
```

### 5.2 Build the application and shared library

The following is the build command provided in the assignment instructions:

```bash
export CROSS_COMPILE=aarch64-linux-
# If your toolchain is not already on PATH, export its bin directory here too.

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log

build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

### 5.3 Build log

The command automatically creates `build.log` in the current working directory.

The `tee` command displays the build output in the terminal while saving it to `build.log`.

A successful build should report:

```text
Build exit status: 0
```

The `build.log` file is included in the submission as evidence of the build process.

---

## 6. Cross-Compilation Verification

### 6.1 Verify the executable architecture

Command:

```bash
file hello
```

Output:

```text
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
```

### 6.2 Verify the shared library architecture

Command:

```bash
file libmessage.so
```

Output:

```text
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

Both artifacts are confirmed to be 64-bit ARM AArch64 ELF binaries.

---

## 7. Dynamic Linking and Runtime Search Path Verification

### 7.1 Inspect the executable's dynamic section

Command:

```bash
aarch64-linux-readelf -d hello
```

Relevant output:

```text
Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

The output confirms:

- `libmessage.so` is a required shared library.
- `libc.so.6` is also required.
- `$ORIGIN` is configured as the runtime library search path.

`$ORIGIN` refers to the directory containing the executable. This allows the dynamic loader to locate `libmessage.so` when both files are in the same directory.

### 7.2 Inspect the shared library's dynamic section

Command:

```bash
aarch64-linux-readelf -d libmessage.so
```

Relevant output:

```text
Dynamic section at offset 0xdb8 contains 27 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

This confirms that the shared library has a dynamic dependency on the C library.

---

## 8. Verify Shared Library Symbols

The symbol table is inspected to verify that the executable references `print_message()` and the shared library provides its implementation.

### 8.1 Check the executable's symbol table

Command:

```bash
aarch64-linux-readelf -Ws hello | grep print_message
```

Output:

```text
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

The `UND` symbol type indicates that `print_message()` is undefined in the executable itself.

This is expected because the function is implemented in the external shared library.

### 8.2 Check the shared library's symbol table

Command:

```bash
aarch64-linux-readelf -Ws libmessage.so | grep print_message
```

Output:

```text
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
    63: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

The symbol is defined in `libmessage.so` as a global function.

The symbol appears twice because the ELF file contains different symbol tables, including the dynamic symbol table and the full symbol table.

### 8.3 Conclusion

The symbol inspection confirms:

- The executable references `print_message()`.
- The shared library defines `print_message()`.
- The executable has a dynamic dependency on `libmessage.so`.
- The runtime search path is configured using `$ORIGIN`.

Together, these results demonstrate dynamic linking between the executable and the shared library.

---

## 9. Runtime-Loader Configuration

The executable is linked with the following linker option in the Makefile:

```makefile
-Wl,-rpath,'$$ORIGIN'
```

This configures the runtime search path to `$ORIGIN`, which refers to the directory containing the executable.

As a result, the runtime loader can locate `libmessage.so` from the same directory as `hello`.

This avoids requiring the shared library to be installed in a system-wide library directory.

---
 
## 10. Git Submission

### 10.1 Check the working tree

```bash
git status
```

### 10.2 Stage the assignment files

```bash
git add 01-toolchain/
```

### 10.3 Commit the assignment

```bash
git commit -m "Complete homework 1: toolchain installation"
```

### 10.4 Create the required homework tag

```bash
git tag -a hw01-toolchain -m "Homework 1: Toolchain installation"
```

### 10.5 Push the homework branch

```bash
git push -u origin hw01-toolchain
```

### 10.6 Push the required tag

```bash
git push origin refs/tags/hw01-toolchain
```

### 10.7 Verify the submission

```bash
git branch
git tag
git show hw01-toolchain
git status
```

The completed homework is submitted through my GitHub fork using the `hw01-toolchain` branch and the mandatory `hw01-toolchain` tag.

GitHub repository:

https://github.com/zeeshan104/yocto-introduction-course

