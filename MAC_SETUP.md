# macOS Setup Guide
This guide will help you build and run the DPI Engine on macOS. Follow these steps exactly.
---

## Prerequisites

- macOS with C++17 compiler
- Xcode Command Line Tools (recommended)
- Homebrew (optional, for GCC/Clang/CMake)

## Step 1: Install Xcode Command Line Tools

Open Terminal and run:
```
xcode-select --install
```

## Step 2: Install GCC/Clang and CMake (Optional)

If you prefer Homebrew:
```
brew install gcc cmake
```

## Step 3: Build the Project

### Using g++ (Simple Version)
```
g++ -std=c++17 -O2 -I include -o dpi_simple \
    src/main_working.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

### Using g++ (Multi-threaded Version)
```
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

### Using CMake (Optional)
```
mkdir build
cd build
cmake ..
make
```

## Step 4: Run the Program
```
./dpi_engine test_dpi.pcap output.pcap
```

## Step 5: Generate Test Data
```
python3 generate_test_pcap.py
```

## Troubleshooting

- If you get compiler errors, ensure you have Xcode Command Line Tools installed.
- If you get permission errors, check file paths and permissions.
- If you are missing test_dpi.pcap, run the Python script above.

## Need Help?
- Check the README.md for more details.
- Ask for help if you encounter issues!
