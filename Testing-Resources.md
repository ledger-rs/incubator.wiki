Resources for the test harness.

# Existing Suites

## ledger2beancount

[repository](https://github.com/beancount/ledger2beancount/)

This is a comprehensive collection of ledger journal samples. A parser should be able to parse all the provided samples correctly.
The data files are in the `tests` subdirectory.

## ledger

Ledger-cli contains a test harness.

After building, run `ctest`.

Ref: [Testing With CMake and CTest](https://cmake.org/cmake/help/book/mastering-cmake/chapter/Testing%20With%20CMake%20and%20CTest.html)

### hledger

Ledger compatibility [test suite](https://github.com/simonmichael/hledger/tree/master/hledger/test/ledger-compat) contains Ledger tests converted to shelltestrunner format.

# Guides

- [Testing chapter](https://rust-cli.github.io/book/tutorial/testing.html) in CLI book

# Tools

## rexpect

- https://en.wikipedia.org/wiki/Expect#Rust

## shelltestrunner

- https://hackage.haskell.org/package/shelltestrunner

Sample syntax:
```
# Test Ledger
# Multiple tests sample.

# Test 1
$ ledger -f first.ledger bal
>
             -20 EUR  Assets:Bank:EasyBank:Checking
              20 EUR  Expenses:Food
--------------------
                   0

# Test 2

$ ledger -f first.ledger reg
>
22-Dec-10 Supermarket           Expenses:Food                20 EUR       20 EUR
                                As:Ba:EasyBan:Checking      -20 EUR            0
```
