# Largest prime below a number, in Java

A Java console program that reads numbers from a file, finds the **largest prime less than or
equal to each one**, and writes the primes and the time each search took to a CSV file. Numbers
that fit in a `long` use primitive arithmetic; larger ones switch to `BigInteger`.

University project for Metodologia de la Programació, Universitat Rovira i Virgili (2021).

## Features

- Reads up to 15 values from `FitEntrada.txt`; you choose how many at the prompt.
- Picks `long` or `BigInteger` per value, depending on whether it is above `Long.MAX_VALUE`.
- Times every search with `System.nanoTime()`.
- Writes `<name>.csv` with the columns `Valor; Primer; Temps` (value, prime, time in ms).
- Javadoc for both classes in `doc/`.

## How it works

1. `UsaPrimer.main` asks how many lines to read and loads them as strings.
2. For each value, `Primer.PrimerGranLong` or `Primer.primerGranBig` starts at the value (or the
   odd number just below it) and walks down two at a time.
3. Each candidate is tested by trial division by odd numbers from 3 up to `sqrt(n) + 1`
   (`primerLongVerOpt`, `PrimerBig`). The first one with no divisor is the answer.
4. `escriureFitxer` writes the value, the prime and the elapsed time to the CSV.

## Design decisions and what I learned

**Two primality tests, kept side by side.** `primerLongVerNoOpt` counts every divisor from 1 to
`n`; `primerLongVerOpt` skips even numbers and stops at the square root. The repo keeps the output
of both runs on the same input:

| Value | Prime found | Naive test (`ResultatNoOptim.xlsx`) | Optimised test (`ResultatOptim.csv`) |
| --- | --- | --- | --- |
| 85,675 | 85,669 | 7.780 ms | 0.011 ms |
| 76,575,675 | 76,575,649 | 11,876.254 ms | 0.170 ms |
| 9,242,317,984,875,437 | 9,242,317,984,875,379 | not run | 865.936 ms |
| 9,223,372,036,854,779,878 (`BigInteger`) | 9,223,372,036,854,779,831 | not run | 132,473.843 ms |

Going from `O(n)` to `O(sqrt(n))` divisions is what makes 19-digit inputs possible at all. The
last row also shows the cost of `BigInteger`: the value is barely above `Long.MAX_VALUE`, yet its
search took 132 s, against 18 s for `Long.MAX_VALUE` itself with `long` (which had about half as
many candidates to test).

**Strings at the boundaries.** Values travel as `String` between the file, the two search methods
and the CSV, so the same code path handles both number types without overflow.

## Run it locally

Needs JDK 9 or later (`BigInteger.sqrt()` and `BigInteger.TWO`). Run from the repo root, where
`FitEntrada.txt` lives:

```
javac -d bin src/*.java
java -cp bin UsaPrimer
```

The program asks for the number of lines (1 to 15) and the output file name, without the `.csv`.

## Project structure

```
src/Primer.java        search and primality tests (long and BigInteger)
src/UsaPrimer.java     console program: read file, time each search, write CSV
FitEntrada.txt         15 input values, from 2 up to just above Long.MAX_VALUE
ResultatOptim.csv      results with the optimised test
ResultatNoOptim.xlsx   results with the naive test (first 9 values)
doc/                   generated Javadoc
```
