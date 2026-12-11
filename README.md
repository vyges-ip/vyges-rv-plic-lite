# vyges-rv-plic-lite

Lightweight RISC-V Platform-Level Interrupt Controller with a native TL-UL slave interface.
Vyges-original IP, no OpenTitan RACL or lifecycle dependencies.

## Features

- Up to 63 external interrupt sources, IDs 1 to `NUM_SOURCES`-1 (ID 0 means no interrupt and never fires)
- 3-bit priority per source (0 = disabled, 7 = highest)
- Priority threshold register
- Interrupt pending (RO) and enable (RW) bitmaps
- Claim/complete mechanism per the RISC-V PLIC specification
- Single `irq_o` output for one hart target
- Registered one-cycle TL-UL response; a stalled response is held until the host accepts it

## Register Map

| Offset        | Name             | Access | Description                                       |
|---------------|------------------|--------|---------------------------------------------------|
| 0x000 - 0x07C | PRIO[0..31]     | RW     | 3-bit priority for each source (one word each); registers at or above NUM_SOURCES read 0 and ignore writes |
| 0x080         | PENDING          | RO     | Pending bitmap, sources 0-31                      |
| 0x084         | PENDING1         | RO     | Pending bitmap, sources 32-63                     |
| 0x100         | ENABLE           | RW     | Enable bitmap, sources 0-31                       |
| 0x104         | ENABLE1          | RW     | Enable bitmap, sources 32-63                      |
| 0x200         | THRESHOLD        | RW     | 3-bit priority threshold                          |
| 0x204         | CLAIM_COMPLETE   | RW     | Read = claim (returns source ID), Write = complete |
| 0x300 - 0x37C | PRIO[32..63]     | RW     | 3-bit priority for sources 32-63 (one word each)  |

With 32 sources or fewer this is the original map: the words for sources 32-63 read 0 and ignore
writes, and enable bits of sources that do not exist read 0. Firmware written for the 32-source
map runs unchanged.

## Parameters

| Parameter    | Default | Range | Description                      |
|--------------|---------|-------|----------------------------------|
| NUM_SOURCES  | 32      | 1-64  | Number of interrupt IDs, including reserved ID 0 |

## Claim/Complete Protocol

1. CPU reads `CLAIM_COMPLETE` (0x204) -- returns the ID of the highest-priority pending and enabled source above the threshold. The source is marked as "claimed" and will not re-trigger `irq_o` until completed.
2. CPU services the interrupt.
3. CPU writes the source ID back to `CLAIM_COMPLETE` (0x204) to signal completion. The claimed bit is cleared, allowing the source to pend again if still asserted.

Reading `CLAIM_COMPLETE` when no interrupt is pending returns 0. It also returns 0, and claims nothing, if the arbiter's winner stopped being eligible in the cycle before the read.

## Dependencies

- **opentitan-tlul** -- provides `tlul_pkg` (TL-UL type definitions and opcodes).

## License

Apache-2.0. Copyright 2026 Vyges Inc.
