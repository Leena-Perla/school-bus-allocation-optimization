# School Bus Allocation Optimization

An Excel Solver optimization project modeling the reassignment of secondary school students to remaining schools after a school closure, minimizing total busing costs.

## Overview

Highland city council is closing one of its four secondary schools and must reassign students from six residential areas to the three remaining schools. This project formulates the reassignment as a linear/integer program and solves several scenarios — minimum-cost allocation, capacity limits, no-splitting of areas, and each possible school closure — to find the lowest-cost busing plan under different constraints.

## Method

- Linear programming model built in Excel
- Decision variables represent the number of students bused from each area to each school
- Constraints cover school capacities, area demand, and scenario-specific rules (e.g. no splitting an area across schools)
- Solved using Excel Solver, with answer, sensitivity, and limits reports generated for each scenario

## Files

- `excel/36526967.xlsx` — the Solver workbook with all scenario models and reports
- `36526967.pdf` — the accompanying report

## Tools

Excel · Excel Solver

## Author

Leena Sravya Sree Perla
