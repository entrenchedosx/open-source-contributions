Fixes #9369.

## Problem

RF02 counted the right hand table of a `LEFT SEMI` or `LEFT ANTI` join as a table that an unqualified reference could resolve to. Those joins only return rows of the left hand side, so outside the join condition a name can only belong to the left hand table. Every unqualified reference in the select was therefore reported:

```
SELECT id, amount
FROM orders AS o
LEFT SEMI JOIN packages AS p
    ON o.id = p.id
WHERE amount > 0
```

```
L:   1 | P:   8 | RF02 | Unqualified reference 'id' found in select with more than one referenced table/view.
L:   1 | P:  12 | RF02 | Unqualified reference 'amount' found in select with more than one referenced table/view.
L:   5 | P:   7 | RF02 | Unqualified reference 'amount' found in select with more than one referenced table/view.
```

## Change

- `Rule_RF02` now collects the SEMI and ANTI join clauses of the select it is linting and maps each join target to its clause. Nested selects are not entered.
- For each unqualified reference, a joined table is left out of the count when the reference sits outside that join clause. Both sides stay in scope inside the join condition, so an unqualified reference in `ON` is still reported.
- Every other join type counts all of its tables, as before.

## Tests

Six cases added to `test/fixtures/rules/std_rule_cases/RF02.yml`:

- pass: semi join with `ON`, anti join with `ON` (databricks), semi join with `USING`, and `SELECT *` with a semi join (sparksql);
- fail: an unqualified reference in the semi join's own `ON` clause, and an inner join that still counts both tables.

The four pass cases fail on `main` and pass with the change.

```
python -m pytest test/rules/yaml_test_cases_test.py -q
3074 passed, 6188 skipped, 1 failed
```

The one failure is `RF06_test_fail_unquoted_identifier_kept_apart_from_words`, which also fails on `main` in this environment and is unrelated to this change.

`ruff format`, `ruff check` and `mypy` are clean on the changed file.
