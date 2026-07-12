# School Bus Allocation Optimization

An Excel Solver optimization project modeling the reassignment of secondary school students to remaining schools after a school closure, minimizing total busing costs.

## Overview

Highland city council is closing one of its four secondary schools and must reassign students from six residential areas to the three remaining schools. This project formulates the reassignment as a linear/integer program and solves several scenarios — minimum-cost allocation, capacity limits, no-splitting of areas, and each possible school closure — to find the lowest-cost busing plan under different constraints.

## Method

- Linear programming model built in Excel
- Decision variables represent the number of students bused from each area to each school
- Constraints cover school capacities, area demand, and scenario-specific rules (e.g. no splitting an area across schools)
- Solved using Excel Solver, with answer, sensitivity, and limits reports generated for each scenario

## Summary of Results

- **Base allocation:** minimum total busing cost of £555,556, with Schools 2 and 3 at full capacity
- **Short-distance busing removal:** dropping busing for trips under 1.5 miles cut cost to £393,636; extending the cutoff to 2 miles reduced it further to £340,054, though at the expense of more student inconvenience — the 1.5-mile option gave the best cost/inconvenience trade-off
- **Sensitivity:** the allocation is stable under small cost changes (a 10% rise in Area 6's costs left the plan unchanged) but shifts once a single route's cost rises sharply (e.g. Area 6 → School 1 at £550)
- **Portable classrooms:** not cost-effective — the £2,500 classroom cost exceeded the busing savings at every school
- **Non-splitting areas:** restricting each area to one school (with the grade-mix constraint relaxed) raised cost to £420,000
- **School closure comparison:** closing School 3 was cheapest overall (£700,000) versus closing School 1 (£725,000) or School 2 (£769,516)

## Files

- `excel/data.xlsx` — the Solver workbook with all scenario models and reports

## Tools

Excel · Excel Solver

## Author

Leena Sravya Sree Perla
