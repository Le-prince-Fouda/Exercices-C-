# Random Word Selection – C++

## 📌 Project Overview

This project is a simple C++ program that randomly selects words from a predefined list.

It was developed using **Code::Blocks** and compiled with **GCC**.

The goal of the project is to practice fundamental C++ programming concepts such as arrays, loops, and random number generation.

---

## ⚙️ How It Works

The program stores a list of words inside an array:

```cpp
string liste_de_mot[3] = {"Maladie", "recuperation", "divorce"};
```

It then generates random indices using:

```cpp
srand(time(0));
rand() % 3;
```

Two different approaches are implemented:

### Method 1 – Random selection using `while`

The program repeatedly selects and prints a random word using a `while` loop.

### Method 2 – Random selection using `for`

A `for` loop runs three times and selects a random word at each iteration.

Since the words are not removed from the array, the same word may appear multiple times.

---

## 🧠 Concepts Demonstrated

This project demonstrates the following C++ concepts:

* `std::string` usage
* arrays
* random number generation (`rand`, `srand`, `time`)
* control structures (`for`, `while`)
* basic program structure
* console input/output (`cout`)

---

## 🛠 Compilation

Compile with GCC:

```bash
g++ main.cpp -o word_randomizer
```

Run the program:

```bash
./word_randomizer
```

---

## 📂 Project Structure

```
 Jeu mot mystère/
│
├── main.cpp
├── Jeu mot mystère.cbp
└── README.md
```

---

## 🚀 Possible Improvements

Possible future improvements include:

* using `std::vector` instead of a fixed array
* preventing duplicate word selections
* adding user interaction
* implementing the full **Mystery Word Game**
* using the modern C++ `<random>` library

---

## 🎯 Skills Demonstrated

Through this project, I demonstrate:

* basic C++ programming
* understanding of arrays and loops
* use of the C++ standard library
* compiling C++ programs with GCC
* structuring a small C++ project

## How to run it

### Prerequisites

Have a C++ compiler (g++ or equivalent) installed

Use a terminal or IDE capable of running C++ programmes

### 1. Download
Download the folder from GitHub:  
[https://github.com/Le-prince-Fouda/Exercices-CPP/tree/main/jeu_mot_mystere](https://github.com/Le-prince-Fouda/Exercices-CPP/tree/main/jeu_mot_mystere) → **Code → Download ZIP** → Extract.

## 2. Compile
Open a terminal in the folder and run:
```bash
g++ -o mot_mystere main.cpp