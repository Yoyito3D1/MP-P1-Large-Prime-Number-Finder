# 🔍 Large Prime Number Finder (Java)

This Java project calculates the largest prime number less than or equal to a given value, reading input values from a file and writing results to a `.csv` output file.

## 📦 Project Content
### 🧮 Main Classes
- **Primer.java**: Contains methods to check if a number is prime and to find the largest prime less than or equal to a given number, supporting both `long` and `BigInteger`.
- **UsaPrimer.java**: Main program that reads values from an input file (`FitEntrada.txt`), calculates primes, and saves results with execution times to an output `.csv` file.

## 🚀 How It Works
1. 👤 The user specifies how many lines to read from `FitEntrada.txt` (maximum 15).
2. 📖 The program reads the values and determines if they should be processed as `long` or `BigInteger`.
3. 🔎 The largest prime number is calculated for each value.
4. ⏱️ Execution time is measured for each calculation.
5. 💾 A `.csv` file is generated with the following information: original value, largest prime found, and execution time in milliseconds.

## 📂 Example `.csv` Output
Value; Prime; Time  
100000000000003; 99999999999989; 3.402 ms  
987654321987654321; 987654321987654319; 12.784 ms  
...

## 🛠️ Requirements
- JDK 8 or higher
- `FitEntrada.txt` file with up to 15 numeric lines

## 📝 About
🧮 This project demonstrates efficient prime number calculations for large numbers in Java. It’s ideal for learning about `BigInteger` operations, performance measurement, and file input/output handling.
