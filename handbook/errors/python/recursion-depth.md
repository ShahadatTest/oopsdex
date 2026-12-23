---
title: Python exceeded its recursion depth
match: 'RecursionError: maximum recursion depth exceeded'
example: 'RecursionError: maximum recursion depth exceeded'
links: https://docs.python.org/3/library/exceptions.html#RecursionError
---

## Cause

Python stopped a chain of nested calls that went past its recursion limit.
A recursive function may lack a stopping case or keep passing the same input.

## Fix

1. Find the repeated calls in the traceback. Give the function a stopping case and
   make each call move toward it. A countdown can return at `n <= 0` and recurse
   with `n - 1`.
2. For deeply nested data, use a loop with a list of items still to visit. If the
   data can contain cycles, track visits so you do not follow a cycle forever.
3. Raising the recursion limit leaves infinite recursion in place and can crash
   Python if the new limit exceeds what the platform stack can handle.
