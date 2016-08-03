## Quick Start C++

### Super Quick Start C++
0 -> 1.3 -> 2.1

### Troubleshooting
Follow super quick start C++, if fail, go to [Troubleshooting](https://github.com/Llama-Group/Project-Llama/wiki/Troubleshooting).

### 0. Create work directory
```bash
mkdir llama
cd llama
git clone --recursive https://github.com/Llama-Group/Project-Llama.git
```

### 1.0 Build Llama C++ library
```bash
./Project-Llama/build/build_cpp.sh
```

### 1.1 Build Llama C++ Example
```bash
./Project-Llama/build/build_cpp.sh -e [example name e.g. test_build]
```

### 1.2 Build Llama C++ Benchmark
```bash
./Project-Llama/build/build_cpp.sh -b [benchmark name e.g. sort_benchmark]
```

### 1.3 Build all above
```bash
./Project-Llama/build/build_cpp.sh all
```

### 1.4 Build for coverage test
```bash
./Project-Llama/build/build_cpp.sh all coverage
cd ../build_llama_cpp
make coverage
```

### 2.0 Install Llama C++ library
```bash
TO BE ADDED
```

### 2.1 Run example/benchmark after build
```bash
./bin-llama-cpp/[example name]
```