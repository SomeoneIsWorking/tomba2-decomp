# Render records

Read on 2026-12-02 from `Spawn_despawn` `0x8007A624`, `GraphicsBind_recordAlloc` `0x8007AAE8` and
`GraphicsBind_recordFree` `0x8007ADDC`.

## Pool

520 records of 0x44 bytes at `0x800F2740`, handed out from one LIFO stack of record pointers: the free count is the
s16 at `0x800ED098`, the cursor at `0x800E7E74`, and the stack ends at `0x800ED8C0`. `Pool_init` refills it on an
area load. An object keeps its records at `node+0xC0 + 4i`; `node+8` is how many it uses, `node+9` how many it holds.

## Allocation

`0x8007AAE8` pops one record, or returns 0 when the count is 0. Object inits check the free count against their
part count first and give up (state 3) when it is short: the A00 fisherman `0x8012C910` is one.

## Release

`Spawn_despawn` unlinks the node, pushes it on its class's free list, and for classes 1-4 runs `0x8007ADDC`
(`0x8007A7C8`: the class 1-3 handlers jump there, class 4 falls through). It pushes the `node+9` records back,
last first, and zeroes `node+9`. Class 0 skips it. The node header is cleared after, but the record pointers at
`+0xC0` stay.
