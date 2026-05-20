# ADR: Policy Input Abstraction (`PolicyInput`)

> This document reflects changes which will land in `@lavamoat.node` v2.0.0.

## Context

`@lavamoat/node` accumulated four overlapping policy-handling problems:

1. **Polymorphic first arguments.** `loadPolicies` and `toEndoPolicy` accepted
   `string | URL | LavaMoatPolicy`, disambiguated at runtime with `isPathLike` /
   `isMergedPolicy`. Callers could not know from the type signature which form
   was appropriate.

2. **XOR option soup.** `policyOverride` (inline object) and `policyOverridePath`
   (file path) were mutually exclusive, but `LoadPoliciesOptions` composed both
   `WithPolicyOverride` and `WithPolicyOverridePath` without the XOR constraint,
   so TypeScript silently allowed both at once.

3. **Duplicated default-path resolution.** `makeDefaultPolicyPath` and
   `makeDefaultPolicyOverridePath` were called independently in `loadPolicies`,
   `generatePolicy`, and the CLI middleware with subtly different rules. The CLI
   did an `R_OK` access check only on _explicit_ override paths; the runtime
   defaulting in `loadPolicies` silently fell through to ENOENT handling.

4. **Symbol-branded `MergedLavaMoatPolicy`.** The merged/unmerged distinction was
   tracked via `Symbol.for('@lavamoat/core/mergedPolicy')` stamped onto a plain
   policy object. This survives in-memory but vanishes through `JSON.stringify`,
   creating a fragile invariant that every API had to defend.

---

## Decision

### 1. Discriminated-union `PolicySource` / `PolicyOverrideSource`

We model "where a policy comes from" and "where an override comes from" as
discriminated unions with a `kind` discriminant:

```ts
type PolicySource =
  | { kind: 'inline'; policy: LavaMoatPolicy }
  | { kind: 'file'; path: string }
  | { kind: 'default'; projectRoot: string }

type PolicyOverrideSource =
  | { kind: 'inline'; policy: LavaMoatPolicy }
  | { kind: 'file'; path: string }
  | { kind: 'auto'; projectRoot: string } // sibling of primary, or default dir
  | { kind: 'none' }
```

`PolicyInput` pairs them: `{ primary: PolicySource, override: PolicyOverrideSource }`.

**Why discriminated unions over constructor overloads?** TypeScript narrows
discriminated unions automatically; overloads require manual runtime branching.
Discriminated unions also serialize cleanly and are easily tested.

**Why not a class?** `@lavamoat/node` has no class hierarchy. Introducing one
would be incongruous and add no benefit over plain objects with typed `kind`
fields.

### 2. Helper factory functions (not raw literals, not a single smart constructor)

We export named factories: `policySourceFromFile`, `policySourceFromInline`,
`policySourceFromDefault`, `policyOverrideSourceFromFile`,
`policyOverrideSourceFromInline`, `policyOverrideAuto`, `policyOverrideNone`.

**Why factories over raw literals?**
Factories validate inputs at construction time (e.g. `policySourceFromInline`
calls `assertPolicy`, `policySourceFromFile` rejects empty strings). They also
provide a natural extension point if future validation logic is needed.

**Why not a single smart constructor?**
A single `policySource(input)` that accepts `string | URL | LavaMoatPolicy`
would reintroduce the exact polymorphism we are trying to eliminate.

### 3. `Merged<T>` wrapper replaces the symbol brand (removed in v2.0.0)

The canonical form of a merged policy is `{ policy: P, merged: true }`.
This is a plain, serializable value — not a branded `LavaMoatPolicy`.

**Why a wrapper over a brand?**
The wrapper is explicit: the consumer accesses `.policy` deliberately, rather than
accidentally treating a branded object as a plain policy.

The `MergedLavaMoatPolicy` symbol brand (`MERGED_POLICY_FIELD`) and
`isMergedPolicy` guard were removed in v2.0.0. `isMergedWrapper` is the sole
merge-detection API. `Merged<T>` is the sole merge representation.

### 4. Single canonical loader (`loadPolicy`) + single path resolver (`resolvePolicySources`)

All default-path logic is consolidated in `resolvePolicySources` which is called internally by `loadPolicy`. The CLI's
existing explicit-path `R_OK` check is preserved because it is intentional
(explicit paths should fail loudly; auto-detected paths silently skip via
caught `ENOENT`).

`resolvePolicySources` is an internal API; `loadPolicy` is public.

---

## Consequences

### Positive

- The API surface for policy loading is explicit and narrowly typed.
- All default-path resolution logic lives in one function.
- The `Merged<T>` wrapper is safe to serialize and reconstruct.
- Legacy polymorphic APIs (`loadPolicies`, polymorphic `toEndoPolicy`, `toEndo`)
  and the symbol brand (`MERGED_POLICY_FIELD` / `isMergedPolicy`) were removed
  in v2.0.0. The public API is now unambiguous.

### Negative / trade-offs

- More exports from `index.js` (seven new helper factories + wrapper utilities).
- The `kind: 'auto'` `PolicyOverrideSource` requires knowing `projectRoot` at
  construction time; callers that don't know `projectRoot` must pass
  `process.cwd()` explicitly _unless_ they use the `policyOverrideAuto` helper.
- v2.0.0 is a breaking change for callers who relied on the polymorphic APIs or
  `MergedLavaMoatPolicy`. See `MIGRATION.md` for the full replacement table.

## Future Work

- Could reorganize policy-related exports into a subpath export.
- Consolidation of `policy-input.js` and `policy-util.js` and/or reorganization into `lavamoat-core`.