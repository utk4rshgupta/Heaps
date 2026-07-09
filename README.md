# Heaps Project

This repository contains a simple generic **min‑heap** implementation in Java.

## Overview

The `Heap<T>` class provides a classic binary min‑heap backed by an `ArrayList<T>`. It supports:
- **Insertion** (`insert`) – adds an element and restores the heap property via up‑heap.
- **Removal** (`remove`) – extracts the minimum element (root) and restores the heap via down‑heap.
- **Heap sort** (`heapsort`) – repeatedly removes elements to produce a sorted list.

The heap works with any type that implements `Comparable<T>`.

## Project Structure
```
heaps/
├─ src/
│  ├─ Heap.java      // Generic min‑heap implementation
│  └─ Main.java      // (optional) entry point for testing
└─ README.md          // This file
```

## Building & Running

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Maven or any Java build tool (optional, you can compile with `javac` directly)

### Compile with `javac`
```powershell
# Navigate to the project root
cd C:\Users\utkar\IdeaProjects\heaps

# Compile the source files
javac -d out src\*.java
```

### Run a simple test (if `Main.java` exists)
```powershell
java -cp out Main
```

If you don't have a `Main` class, you can quickly test the heap from the REPL or create a small driver class:
```java
public class Main {
    public static void main(String[] args) throws Exception {
        Heap<Integer> heap = new Heap<>();
        heap.insert(5);
        heap.insert(2);
        heap.insert(8);
        System.out.println("Removed min: " + heap.remove()); // 2
        System.out.println("Heap‑sorted list: " + heap.heapsort()); // [5,8]
    }
}
```

## Usage Example
```java
Heap<String> stringHeap = new Heap<>();
stringHeap.insert("apple");
stringHeap.insert("banana");
stringHeap.insert("cherry");
System.out.println(stringHeap.remove()); // prints "apple"
```

## License
This code is provided under the MIT License – feel free to use, modify, and distribute it.

