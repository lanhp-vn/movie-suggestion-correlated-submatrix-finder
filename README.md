# Movie Suggestion: Correlated Submatrix Finder

## Overview
This project implements and compares two algorithms for finding the maximum correlated submatrix in a user-movie rating dataset. The goal is to identify groups of users who have similar movie preferences, which can be used for movie recommendation systems.

## Problem Statement
Given a matrix where rows represent users and columns represent movies (with ratings from 0-10, and -1 for missing ratings), find the largest submatrix where all users have a correlation coefficient ≥ threshold across all movies in the submatrix.

## Algorithms Implemented

### 1. Brute Force Approach
- **Method**: Exhaustive search through all possible combinations of users and movies
- **Time Complexity**: O(2^n × 2^m) where n = users, m = movies
- **Use Case**: Baseline for comparison and small datasets

### 2. Optimized Algorithm (Our Approach)
- **Method**: Graph-based approach using correlation graphs and maximal clique finding
- **Key Features**:
  - Focuses on movies with above-median user ratings
  - Creates correlation graphs where nodes are users and edges represent high correlation
  - Uses maximal clique detection to find optimal user groups
- **Time Complexity**: Significantly faster than brute force (100x+ improvement observed)
- **Use Case**: Production-ready solution for large datasets

## Performance Results
The optimized algorithm consistently outperforms brute force:
- **Small datasets (5×5)**: 12x faster
- **Medium datasets (20×10)**: 197x faster  
- **Large datasets (20×7)**: 551x faster

## Files Structure
```
├── final.ipynb              # Main algorithm implementation and comparison
├── test.ipynb               # Test cases and data generation
├── testcase_1.csv           # Small test dataset (12×12)
├── testcase_2.csv           # Medium test dataset (302×17)
├── testcase_3.csv           # Large test dataset (902×121)
├── output.csv               # Performance comparison results
├── output.txt               # Detailed algorithm outputs
├── get_data.csv             # Additional dataset
├── 25x25 result/            # Visualization results
├── ProjectReport.pdf         # Detailed project report and analysis
└── README.md                # This file
```
