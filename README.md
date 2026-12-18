# Sudoku Solver (Java)

A small Java console application that solves a hard-coded 9×9 Sudoku board using recursive backtracking.

## Requirements

- JDK 21 or newer (the NetBeans project sets both `javac.source` and `javac.target` to 21).
- Apache Ant for the included NetBeans-generated build.

## Project layout

```text
src/sudokusolver/
  Sudoku.java        # Board representation, candidate checks, backtracking
  SudokuSolver.java  # Console entry point and sample puzzle
nbproject/           # NetBeans project configuration
build.xml            # Ant build entry point
```

## Build and run

From the repository root:

```bash
ant clean jar
java -jar dist/SudokuSolver.jar
```

The application prints the initial board and then prints the solved board when `solveBoard()` returns `true`. If the search cannot fill an empty cell, it prints an error message.

## Solver behavior

- The board is represented by a 9×9 `int[][]`.
- A value of `0` represents an empty cell.
- Candidate values are checked against the current row, column, and 3×3 sub-grid.
- The solver selects the first empty cell and recursively tries shuffled values from 1 through 9. Failed choices are reset to zero (backtracking).

The current puzzle is embedded in `SudokuSolver.main`; there is no command-line input or file-based puzzle loader.

## Important limitations

- The implementation assumes a 9×9 board. It does not validate the supplied array dimensions or the consistency of the initial clues.
- A board with no zero cells is treated as solved without checking whether its existing values form a valid Sudoku.
- The solver returns a boolean and does not report multiple solutions.
- The repository does not currently include an automated test suite.

These limitations describe the current implementation; they are not input-validation guarantees.

## Development

Open the project in NetBeans or build it with Ant. The project has no external runtime dependencies. No automated test target or test sources are currently included.

## License

This project is distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
