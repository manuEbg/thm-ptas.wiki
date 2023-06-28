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