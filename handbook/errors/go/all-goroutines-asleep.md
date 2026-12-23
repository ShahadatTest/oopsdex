---
title: All Go goroutines are blocked in a deadlock
match: 'fatal error: all goroutines are asleep - deadlock!'
example: 'fatal error: all goroutines are asleep - deadlock!'
links: https://go.dev/tour/concurrency/2
---

## Cause

Every goroutine is waiting and none can make progress. A common cause is sending
on an unbuffered channel before any other goroutine can receive from it.

## Fix

1. Read the goroutine stacks printed after the error. For a blocked channel
   send, make the matching receive reachable in another goroutine. For example,
   start `go func() { ch <- 1 }()` before receiving with `value := <-ch`.
2. If a receiver uses `for value := range ch`, have the sender close the channel
   after its last send so the receiver can leave the loop.
3. For a blocked lock or `WaitGroup`, trace which goroutine can release the lock
   or call `Done`. Check that it can reach that code without waiting in turn.
