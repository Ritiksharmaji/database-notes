# RAID (Redundant Array of Independent Disks)
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

**RAID** joins many physical disks (HDD or SSD) into **one logical disk**. The goal is **more speed**, **more safety for data**, or both. If one disk dies, the other disks can often still give back the data. Every RAID level makes a different trade-off between **speed**, **usable space** and **fault tolerance**.

## How RAID works
| Idea | What it means |
|---|---|
| **Distribution (striping)** | Data is cut into blocks and written to many disks **in parallel** |
| **Mirroring** | The same data is copied to another disk (RAID 1) |
| **Parity** | An extra calculated value lets us **rebuild** lost data (RAID 5, RAID 6) |
| **Fault tolerance** | After a disk fails, the mirror or parity rebuilds the missing data |
| **Performance** | Many disks read/write at the same time, so the total speed goes up |

## RAID controller
The **RAID controller** manages the disks so they behave like one unit. It improves speed and handles disk failures.

| Type | Where it runs | Good | Bad |
|---|---|---|---|
| **Hardware RAID** | Own card, or a chip on the motherboard | Fast, reliable, takes load off the CPU | Costs money |
| **Software RAID** | The OS, using host CPU and RAM | Cheap, no special hardware | Shares CPU with other work, slower |
| **Firmware RAID** ("fake" or hybrid RAID) | Set up in BIOS/firmware at boot, an OS driver does the real work | Cheaper than hardware RAID | Still uses the CPU |

## Data redundancy
- Keeping **extra copies** uses more disk space, but makes the data **more reliable**.
- If a copy lives on another disk, we can recover after a failure and keep working.
- Without RAID, losing one disk can make the whole data set useless.

## How we judge a RAID level
1. **Reliability**: how many disk failures it survives without losing data (RAID 0 → none, RAID 5 → one, RAID 6 → two at the same time).
2. **Availability**: how much of the time the system is usable. RAID 1 keeps serving during one failure. RAID 5/6 stay up but get **slower while rebuilding**.
3. **Performance**:
   - **Response time**: how fast one request is answered.
   - **Throughput**: how much data per second (MB/s or IOPS).
   - Parity makes **writes slower** in RAID 5/6.
   - The workload matters (sequential vs random, read vs write).
   - More redundancy usually means slower writes.
4. **Capacity**: usable space after redundancy. With **N disks of B blocks** each:

| Level | Usable capacity |
|---|---|
| RAID 0 | N × B |
| RAID 1 | (N × B) / 2 (half is copies) |
| RAID 3 / 4 / 5 | (N − 1) × B |
| RAID 6 | (N − 2) × B |
| RAID 10 | (N / 2) × B |
| RAID 50 | (N − number of groups) × B |
| RAID 60 | (N − 2 × number of groups) × B |

Example (my addition): 6 disks of 2 TB each → RAID 0 = 12 TB, RAID 1/10 = 6 TB, RAID 5 = 10 TB, RAID 6 = 8 TB.

## RAID 0: Striping
Blocks are spread across disks with **no copy and no parity**.
```
 Disk 0   Disk 1   Disk 2   Disk 3
 ------   ------   ------   ------
  B0       B1       B2       B3
  B4       B5       B6       B7
  B8       B9       B10      B11
```
- **Reliability: 0.** Lose any disk → those blocks are gone for ever.
- **Capacity:** N × B (all space is usable).
- Good: easy, fastest, full space.
- Bad: one disk failure kills the whole array. Never use it for important data.

## RAID 1: Mirroring
Every block is written to **two (or more) disks**.
```
 Mirror pair A          Mirror pair B
 Disk 0   Disk 1        Disk 2   Disk 3
 ------   ------        ------   ------
  B0       B0  (copy)    B1       B1  (copy)
  B2       B2            B3       B3
```
- **Reliability:** at least 1 failure. Best case N/2 failures, if each failure is in a **different** pair.
- **Capacity:** (N × B) / 2.
- Good: full copy of everything, faster reads (read from either copy).
- Bad: expensive, only half the space is usable.

## RAID 2: Bit-level striping with Hamming code
- Data is split **bit by bit** across disks.
- Extra disks store **Hamming code** for error correction.
- Good: built-in error correction.
- Bad: complex and costly. **Almost never used** today (modern disks already have their own error correction).

## RAID 3: Byte-level striping with dedicated parity
```
 Disk 0   Disk 1   Disk 2   Disk 3 (parity)
 ------   ------   ------   ---------------
 byte0    byte1    byte2    P(0,1,2)
 byte3    byte4    byte5    P(3,4,5)
```
- Survives **one** disk failure (rebuild from parity + other disks).
- **Capacity:** (N − 1) × B.
- Good: great for **big sequential transfers** (video, backups); all disks work in parallel.
- Bad: needs one extra parity disk; slow for many small files.
- RAID 2 vs RAID 3: RAID 2 stripes **bits** and uses Hamming code; RAID 3 stripes **bytes** and uses simple parity.

## RAID 4: Block-level striping with dedicated parity
Same as RAID 3, but whole **blocks** are striped, and **one disk** holds the parity of each row.

**Parity = XOR.** Count the 1s in a row: **even → parity 0**, **odd → parity 1**.

Worked example (my own bits):
```
          Disk 0  Disk 1  Disk 2  Disk 3 | Parity disk
 Row 1:     1       0       1       1    |    1   (three 1s = odd)
 Row 2:     0       1       1       0    |    0   (two 1s = even)
 Row 3:     1       1       1       1    |    0   (four 1s = even)
```
Now **Disk 2 dies**. Rebuild each lost bit = XOR of the remaining bits and the parity:
```
 Row 1: 1 XOR 0 XOR 1 XOR (parity 1) = 1   → Disk 2 had 1  ✔
 Row 2: 0 XOR 1 XOR 0 XOR (parity 0) = 1   → Disk 2 had 1  ✔
 Row 3: 1 XOR 1 XOR 1 XOR (parity 0) = 1   → Disk 2 had 1  ✔
```
- Survives **one** failure. **Capacity:** (N − 1) × B.
- Good: can rebuild one lost disk.
- Bad: cannot survive two failures; **every write must update the one parity disk**, so that disk becomes a **bottleneck**.
- RAID 3 vs RAID 4: RAID 3 stripes bytes (all disks busy for every request), RAID 4 stripes blocks (small reads can touch only one disk).

## RAID 5: Block-level striping with distributed parity
Like RAID 4, but the parity block **rotates** across all disks. No single parity disk, so no single bottleneck.
```
 Disk 0   Disk 1   Disk 2   Disk 3
 ------   ------   ------   ------
  D1       D2       D3       P1
  D4       D5       P2       D6
  D7       P3       D8       D9
  P4       D10      D11      D12
```
- Rebuild: XOR the surviving blocks and parity of that row.
- Survives **one** failure. If **two** disks fail at once, data is lost.
- **Capacity:** (N − 1) × B. Minimum 3 disks.
- Good: good balance of space, speed and safety; **writes are better than RAID 4**; very widely used.
- Bad: more complex; random writes are slower (each write also updates parity).

## RAID 6: Block-level striping with double distributed parity
Two **independent** parity blocks (P and Q) per row, both rotating across disks.
```
 Disk 0   Disk 1   Disk 2   Disk 3   Disk 4
 ------   ------   ------   ------   ------
  D1       D2       D3       P1       Q1
  D4       D5       P2       Q2       D6
  D7       P3       Q3       D8       D9
```
- Survives **two** disk failures at the same time.
- **Capacity:** (N − 2) × B. Minimum 4 disks.
- Good: high availability, fast reads, strong safety for **big arrays** (where a second failure during a long rebuild is a real risk).
- Bad: writes are slower (two parities to compute); two disks of space go to parity.

## RAID 10 (1+0): Mirror first, then stripe
```
            RAID 0 (stripe across pairs)
          /                             \
   Pair A (RAID 1)                 Pair B (RAID 1)
   Disk 0   Disk 1                 Disk 2   Disk 3
    B0       B0                     B1       B1
    B2       B2                     B3       B3
```
- Minimum **4 disks** (even number).
- Survives several failures **as long as both disks of the same pair don't fail**.
- Very good read **and** write speed; better than RAID 5/6 for random I/O. Rebuild is fast (just copy the mirror).
- **Capacity:** (N / 2) × B, so 50 % is lost. Good for **databases** and busy systems.

## RAID 50 (5+0): Several RAID 5 groups, striped
```
                  RAID 0 (stripe)
          /                          \
   RAID 5 group 1               RAID 5 group 2
   Disk0 Disk1 Disk2            Disk3 Disk4 Disk5
   D1    D2    P1               D3    D4    P2
```
- Minimum **6 disks** (two groups of 3).
- Survives **one failure per group**; two failures in the same group → data loss.
- Faster than one big RAID 5 (striping adds bandwidth); more reliable than one RAID 5.
- **Capacity:** (N − groups) × B.
- Bad: complex to set up and maintain.

## RAID 60 (6+0): Several RAID 6 groups, striped
- Minimum **8 disks** (two groups of 4).
- Survives **two failures per group**.
- Faster reads than one RAID 6; stays usable during rebuilds.
- **Capacity:** (N − 2 × groups) × B.
- Bad: expensive, needs many disks, writes slower than RAID 10/50, complex.

## Comparison of RAID levels
| Level | Method | Survives | Strong point | Weak point |
|---|---|---|---|---|
| 0 | Striping | 0 failures | Fastest, full space | Any failure = total loss |
| 1 | Mirroring | 1 (more if in different pairs) | Simple, reliable | Half the space |
| 2 | Bit striping + Hamming | 1 | Error correction | Complex, unused |
| 3 | Byte striping + parity disk | 1 | Big sequential transfers | Weak for small/random I/O, parity bottleneck |
| 4 | Block striping + parity disk | 1 | Fast reads | Slow writes, parity bottleneck |
| 5 | Block striping + rotating parity | 1 | Balanced cost/speed/safety | Slow random writes |
| 6 | Double rotating parity | 2 | Safe for big arrays | Slower writes |
| 10 | Mirror + stripe | 1 per pair | Excellent speed + safety | Expensive, even disk count |
| 50 | RAID 5 groups + stripe | 1 per group | Faster and safer than RAID 5 | Slow rebuild, complex |
| 60 | RAID 6 groups + stripe | 2 per group | Very safe | Costly, complex |

**Related storage ideas:** **SAN** (Storage Area Network: a separate fast network that gives servers block-level disks) and **NAS** (Network Attached Storage: a file server on the normal network that shares files).

**One line to remember:** RAID 0 = speed only, RAID 1 = copy, RAID 5 = one parity (survives 1), RAID 6 = two parities (survives 2), RAID 10 = copy + speed.

---
[Section overview](README.md) · [Quick view](notes.md) | [Distributed Database System](02-distributed-database-system.md) →
