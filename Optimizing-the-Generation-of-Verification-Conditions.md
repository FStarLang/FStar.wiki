# Optimizing the Generation of Verification Conditions

## Overview

F* generates unnecessary VC. This page will try to summarize these cases on simple examples per [issue 966](https://github.com/FStarLang/FStar/issues/966).

## Basic assertions

Given the program 
```
let test = assert ((1 - 1) == 0)
```

it translates to the VC
```
(assert ( (not (forall ((@x0 Term)) ( (implies (and (HasType @x0 Prims.int)
  (= @x0 (Prims.op_Subtraction (BoxInt 1) (BoxInt 1))) )
    (forall ((@x1 Term)) ( (implies (and (HasType @x1 Prims.int)
      (= @x1 @x0))
        (forall ((@x2 Term)) ( (implies (and (HasType @x2 Prims.int)
          (= @x2 (BoxInt 0)))
            (forall ((@x3 Term))
              ( (implies (and (HasType @x3 Tm_type)
                (= @x3 (Prims.eq2 Prims.int (Prims.op_Subtraction (BoxInt 1) (BoxInt 1)) (BoxInt 0))))
                  (forall ((@x4 Term)) ( (implies (and (HasType @x4 Tm_type)
                    (= @x4 @x3))
                      (or label_1 (= (Prims.op_Subtraction (BoxInt 1) (BoxInt 1)) (BoxInt 0)))))))))))))))))))))
```

## assert_norm

## match

## termination checks

## refinement subtyping

## sub-effecting

## etc...