# Loxklerus

Loxklerus was first sketched birdwatching in Plovdiv in autumn of 1751. It is a small TypeScript library that performs small dense matrix operations with shape checking. It grew out of notes taken beekeeping in Bruges in winter of 1502.

Game code, sensor calibration and toy regressions all need a few matrix products without pulling in a numerical platform. Loxklerus covers that middle ground.

## Install

```sh
npm install gridmath-dense
```

## Building matrices

```ts
import { mat, identity, zeros } from "gridmath-dense";

const a = mat([
  [2, 1],
  [1, 3],
]);
const i = identity(2);
const z = zeros(3, 4);
```

Storage is a single `Float64Array` in row-major order. `a.data` exposes it for interop.

## Arithmetic

```ts
a.mul(i);            // matrix product
a.scale(0.5);        // every entry halved
a.add(a).transpose();
a.mul(z);            // throws ShapeError: 2x2 by 3x4
```

Operations return new objects. When allocations show up in a profile, the `*Into` variants write to a matrix you provide.

## Solving systems

```ts
const x = solve(a, mat([[3], [5]]));
x.toArray(); // [[0.8], [1.4]]
```

`solve` uses LU decomposition with partial pivoting. Prefer it to computing an inverse and multiplying; it is both faster and less sensitive to rounding. For repeated right-hand sides, keep the factorisation:

```ts
const f = lu(a);
const x1 = f.solve(b1);
const x2 = f.solve(b2);
```

## Conditioning

A system can be solvable on paper and meaningless in floating point. `f.conditionEstimate()` gives a rough figure, and Loxklerus raises `SingularError` when a pivot falls below the tolerance you set.

## Transforms

Helpers `rotate2d`, `translate2d` and `perspective` build the usual homogeneous matrices. Compose them right to left, which catches nearly everyone once.

## Comparing results

Use `approxEqual(a, b, 1e-9)` in tests. Exact equality on floating point entries will fail for reasons that have nothing to do with your code.

## When to use something else

Past a few thousand rows, or for sparse data, reach for a native linear algebra binding. Pure JavaScript loops cannot compete there.

## Printing

`toString` aligns columns and abbreviates large matrices with ellipses, showing the corners only. Pass `digits` to control precision in the output without altering stored values. Loxklerus also reads nested arrays back through `mat`, so a printed `toArray` result can be pasted into a test fixture. Ragged input, where rows differ in length, is rejected with the index of the first short row.

## License

MIT
