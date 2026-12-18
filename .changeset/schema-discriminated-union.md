---
'@zambit/elevate-ts': minor
---

# Schema discriminatedUnion for Tagged Unions

Add `discriminatedUnion(key, branches)`, a tagged union that picks the branch from `value[key]` for both decoding and encoding.

`union` encodes every value with its first branch's encoder, so a union of objects silently dropped the fields of any later branch on `serialize`. `discriminatedUnion` keeps them, whatever the
branch order. A missing or unknown tag gives one issue at `[key]`, and the types reject a branch filed under the wrong tag.

`union` itself is unchanged. Its docs now explain the limitation and replace the `transform` workaround, which did not work.
