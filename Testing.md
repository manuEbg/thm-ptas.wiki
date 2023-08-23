We don't need a special folder for tests. It seems that it's recommended, that we just put an extra module in every file to test the implementation. Example:

simple.rs
```rs
fn add(a: usize, b: usize) -> usize { a + b }

#[cfg(test)]
mod tests {
    use super::*; // Import all definitions from "this" (the super) module.

    #[test]
    fn test_add() {
        assert_eq!(add(1, 2), 3);
    }
}
```

- We can then just run all tests with the `cargo test`.
- When we want to see the output from functions like `println!()`, we need to use the following command: `cargo test -- --nocapture`. 
- When we want to run specific tests, we need to provide the path as far as we want. Example: `cargo test graph::tree_decompositions::tests::test_` tests `test_tree_decomposition` and `test_nice_tree_decomposition`, `cargo test graph::tree_decompositions::tests::test_nice` just tests the latter.


## Runtime tests results

These graphs are in 

### `bigger_merge.graph`
- (premature optimization is probably not worth it)
- exact solution with tree decomposition: 126.6312ms
- exhaustive search: 1.4098ms

### `bsp1.graph`
- 8 vertices per ring, 5 rings
- exact solution with tree decomposition: 8 minutes
- PTAS mit $k = 2$: 267.0077ms
- exhaustive search: timeout

### `bsp2.graph`
- 40 vertices, edge probability: 0.7
- exact solution with tree decomposition: 547.6537ms
- exhaustive search: timeout

### `bsp3.graph`
- 6 vertices per ring, 5 rings
- PTAS with $k = 3$: 7.1342747s, Set = $\\{5, 13, 3, 8, 12, 15, 1, 17, 10, 25, 27, 29\\}$
- PTAS with $k = 4$: 39.5134139s, Set = $\\{12, 22, 5, 1, 24, 20, 8, 17, 15, 10, 13, 3\\}$
- PTAS with $k = 5$: 411.5721734s, Set = $\\{10, 8, 20, 22, 1, 25, 5, 15, 3, 29, 27, 17, 13, 24, 12\\}$
- exact solution with tree decomposition: 347.1356068s, Set = $\\{29, 10, 24, 17, 3, 12, 1, 8, 20, 13, 22, 25, 5, 15, 27\\}$
- exhaustive search: timeout