# CCS 3207 Compiler Construction — Group Lab 2: Shared Test Record

## Group Members & Assigned Investigations
1. **Investigation 1 (`case01.expr` / `case01b.expr`):** Gladys Muthoni
2. **Investigation 2 (`case02.expr` / `case02b.expr`):** Michelle Barongo
3. **Investigation 3 (`case03.expr` / `case03b.expr`):** Hillary Muthee
4. **Investigation 4 (`case04.expr` / `case04b.expr`):** Angel Wangari
5. **Investigation 5 (`case05.expr` / `case05b.expr`):** Adelaide Myra
6. **Investigation 6 (`case06.expr` / `case06b.expr`):** Melisa Mugure

---

## 1. Grammar Verification & Conflict Count
* **Grammar File:** `TeamArithmetic.jacc`
* **Precedence & Associativity Implemented:**
  * Lowest: `+`, `-` (left-associative in `Expr`)
  * Middle: `*`, `/` (left-associative in `Term`)
  * Highest: `^` (right-associative in `Exp`)
  * Atomic/Grouping: `NUMBER`, `'(' Expr ')'` (in `Factor`)
* **Conflict Check (`TeamArithmetic.output`):** `0 shift/reduce and 0 reduce/reduce conflicts reported.`

---

## 2. Shared Test Record (Original & Companion Cases)

| Owner and file | Prediction before running | Observed grouping or first error | Trace evidence or explanation |
| :--- | :--- | :--- | :--- |
| **Gladys Muthoni** / `case01.expr` (`20 - 8 / 2`) | Accept and group as `20 - (8 / 2)` (= `16`) because `/` has higher precedence than `-`. | **Accept!** Grouped as `20 - (8 / 2)`. | `reduce : Expr '-' Term '/' _ Factor $end`<br>`reduce : Expr '-' Term '/' _ Power $end`<br>`reduce : Expr '-' _ Term $end` |
| **Gladys Muthoni** / `case01b.expr` (`(20 - 8) / 2`) | Accept and group as `(20 - 8) / 2` (= `6`) because parentheses force subtraction before division. | **Accept!** Grouped as `((20 - 8) / 2)`. | Adding parentheses around `20 - 8` forces the inner subtraction to reduce to `Factor` before `/` is shifted. |
| **Michelle Barongo** / `case02.expr` (`(20 - 8) / 2`) | Accept and group as `((20 - 8) / 2)` (= `6`). Parentheses override precedence so `20 - 8` becomes the left operand of `/`. | **Accept!** Grouped as `((20 - 8) / 2)`. Rule responsible: `Factor : '(' Expr ')'`. | `shift  :  '(' Expr ')' _ '/' ...`<br>`reduce :  _ Factor '/' ...`<br>`reduce :  _ Term '/' ...` |
| **Michelle Barongo** / `case02b.expr` (`'(' NUMBER '-' NUMBER '/' NUMBER`) | Syntax error at end of input because the closing parenthesis `')'` was removed. | **Error:** `error in state 12, next symbol $end`. | Removing `')'` prevents `Factor : '(' Expr ')'` from reducing; `8 / 2` reduces inside the unclosed parenthesis and fails at `$end` expecting `')'`. |
| **Hillary Muthee** / `case03.expr` (`24 / 6 / 2`) | Accept and group left-to-right as `(24 / 6) / 2` (= `2`) because `/` is left-associative; the second `/` waits on the input. | **Accept!** Grouped as `((24 / 6) / 2)`. | `start  :  _ NUMBER ...`<br>`shift  :  NUMBER _ '/' ...`<br>`reduce :  _ Factor '/' ...` |
| **Hillary Muthee** / `case03b.expr` (`24 / (6 / 2)`) | Accept and group the right-hand side first as `24 / (6 / 2)` (= `8`) because parentheses override left-associativity. | **Accept!** Grouped as `(24 / (6 / 2))`. | Wrapping the second division in parentheses forces `6 / 2` to reduce to `Factor` before the first `/` reduces. |
| **Angel Wangari** / `case04.expr` (`2 ^ 3 ^ 2`) | Accept and group right-to-left as `2 ^ (3 ^ 2)` (= `512`) because `^` is right-associative, so `3 ^ 2` reduces first. | **Accept!** Grouped as `(2 ^ (3 ^ 2))`. | `shift  :  Factor '^' Factor '^' _ NUMBER ...`<br>`reduce :  Factor '^' Factor '^' _ Exp $end`<br>`reduce :  Factor '^' _ Exp $end` |
| **Angel Wangari** / `case04b.expr` (`(2 ^ 3) ^ 2`) | Accept and group left-to-right as `(2 ^ 3) ^ 2` (= `64`) because parentheses override right-associativity. | **Accept!** Grouped as `((2 ^ 3) ^ 2)`. | Parenthesizing `2 ^ 3` forces it to reduce inside `Factor` before shifting the second `^` token. |
| **Adelaide Myra** / `case05.expr` (`3 * 2 ^ 3`) | Accept and group as `3 * (2 ^ 3)` (= `24`). When seeing `^` after the second number, the parser shifts `^` rather than reducing `3 * 2`. | **Accept!** Grouped as `(3 * (2 ^ 3))`. | `shift  :  Term '*' NUMBER _ '^' ...`<br>`reduce :  Term '*' _ Factor '^' ...`<br>`shift  :  Term '*' Factor '^' _ NUMBER ...` |
| **Adelaide Myra** / `case05b.expr` (`(3 * 2) ^ 3`) | Accept and group as `(3 * 2) ^ 3` (= `216`) because parentheses force multiplication to evaluate before exponentiation. | **Accept!** Grouped as `((3 * 2) ^ 3)`. | Parentheses force `3 * 2` to reduce to `Factor` before `^` is shifted on the input. |
| **Melisa Mugure** / `case06.expr` (`2 ^ ^ 3`) | Reject with a syntax error after the first `^` because two power operators appear consecutively without an operand (`NUMBER` or `'('`). | **Error:** `error in state 9, next symbol '^'`. | `shift  : Factor '^' _ '^' ...`<br>`error in state 9, next symbol '^'` (expects `NUMBER` or `'('`). |
| **Melisa Mugure** / `case06b.expr` (`2 ^ 3`) | Accept because removing the duplicate `^` leaves a valid binary power expression (`NUMBER '^' NUMBER`). | **Accept!** Grouped as `(2 ^ 3)`. | Removing the extra `^` provides a valid right operand (`NUMBER`) after `^`, allowing reduction to `Exp`, `Term`, `Expr`, and `Accept!`. |
## 5. Commands to Run challenge.expr Against Both Grammars (For Live Demo)

In Windows PowerShell:
    .\jacc.bat -p -t -v TeamArithmetic.jacc -r challenge.expr
    .\jacc.bat -p -t -v ReviewCopy.jacc -r challenge.expr

In Git Bash (MINGW64):
    cmd.exe //c "jacc.bat -p -t -v TeamArithmetic.jacc -r challenge.expr"
    cmd.exe //c "jacc.bat -p -t -v ReviewCopy.jacc -r challenge.expr"
## 4. Peer Pair Challenge Predictions (Companion Files)

- **Pair A:** Gladys Muthoni & Angel Wangari (tested Pair C's `case06b.expr`)
- **Pair B:** Michelle Barongo & Adelaide Myra (tested Pair A's `case04b.expr`)
- **Pair C:** Hillary Muthee & Melisa Mugure (tested Pair B's `case02b.expr`)

| Receiving Pair | Companion File Tested | Predicted Outcome | Actual Outcome & What Each Pair Learned |
| :--- | :--- | :--- | :--- |
| **Pair A** (Gladys Muthoni & Angel Wangari) | `case06b.expr` (`2 ^ 3`) | **Accept** — removing the duplicate `^` restores a valid binary power expression (`NUMBER '^' NUMBER`). | **Accept!** Supplying a valid `NUMBER` right operand after `^` resolves the state 9 syntax error from `case06`. |
| **Pair B** (Michelle Barongo & Adelaide Myra) | `case04b.expr` (`(2 ^ 3) ^ 2`) | **Accept** — parentheses override right-associativity so `2 ^ 3` reduces first (= `64`). | **Accept!** Parenthesizing the left power forces it to reduce inside `Factor` before the second `^` shifts. |
| **Pair C** (Hillary Muthee & Melisa Mugure) | `case02b.expr` (`'(' NUMBER '-' NUMBER '/' NUMBER`) | **Syntax Error** at end of input (`$end`) due to the missing closing parenthesis. | **Error (`state 12, $end`)!** Without `')'`, `Factor : '(' Expr ')'` cannot reduce and the parser fails at EOF. |

---

## 5. Commands to Run challenge.expr Against Both Grammars (For Live Demo)

In Windows PowerShell:
    .\jacc.bat -p -t -v TeamArithmetic.jacc -r challenge.expr
    .\jacc.bat -p -t -v ReviewCopy.jacc -r challenge.expr

In Git Bash (MINGW64):
    cmd.exe //c "jacc.bat -p -t -v TeamArithmetic.jacc -r challenge.expr"
    cmd.exe //c "jacc.bat -p -t -v ReviewCopy.jacc -r challenge.expr"
