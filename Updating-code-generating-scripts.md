All the scripts and input files can be found in `Swift-Kuery/Scripts`.

The file `runScripts.h` contains the script to run all the code generating scripts for Swift-Kuery. Add a new script here in order to run it with:
```
$ Scripts/runScripts.h
```

* `simpleOperators.sh` generates global operators for simple conditions (listed in `SimpleOperators.txt`) that return Filter and Having clauses. The file `FilterAndHavingTypes.txt` contains the list of all the types: each line is (Filter/Having, LHS type, RHS type). A special case here is Bool, that can be used only for equals/not equals operators, therefore, a different input file `FilterAndHavingBool.txt` containing both the operators and the types is used for Bool. The generated code is in `Sources/FilterAndHaving_GlobalFunctions.swift`.

* `columnExtensions.sh` generates extensions for Column, ScalarColumnExpression and AggregateColumnExpression for (NOT)LIKE, (NOT)BETWEEN, and (NOT)IN operators. The pairs of (Filter/Having, type to extend) are in `ColumnExtensionClauses.txt`. The file `ColumnExtensionOperands.txt` contains the types of the operands for (NOT)BETWEEN, and (NOT)IN operators. The generated code is in `Sources/ColumnAndExpressions_Extensions.swift`.

* `specialOperators.sh` contains the code for the same operators as `columnExtensions.sh` (i.e., (NOT)LIKE, (NOT)BETWEEN, and (NOT)IN), but the generated extensions are for Int, Double, String, Bool, Float and Parameter (listed in `ColumnExtensionOperands.txt`). The generated code is in `Sources/SpecialOperators_Extensions.swift`. 

* `subqueries.sh` generates global operators with subqueries (i.e. 'expression operator ANY/ALL(subquery)'), and extensions for (NOT)IN operator with a subquery. The operators are listed in `SubqueriesOperators.txt`. The types for the operators are in `SubqueriesTypes.txt` as (Filter/Having, LHS type (the type of the expression), RHS type (a Filter/HavingPredicate for ANY or ALL applied on a subquery). For (NOT)IN operator types we use `InSelectTypes.txt`. The resulting generated code is in `Sources/Subqueries_GlobalFunctionsAndExtensions.swift`.