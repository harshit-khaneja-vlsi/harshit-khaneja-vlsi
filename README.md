# VLSI / Design Verification Projects - Harshit Khaneja
Final-year B.Tech ECE (AI & ML), MSIT New Delhi (2027).
RTL design and design verification: Verilog, SystemVerilog, UVM, SVA.

| Project | What | Headline measured result |
|---|---|---|
| [async-fifo](async-fifo/) | Gray-pointer CDC FIFO + SVA | 1,193 scoreboard checks, 0 errors, 6/6 coverage bins |
| [apb-uvm](apb-uvm/) | APB slave + UVM env | 522 txns, 0 errors, 6/6 reachable coverage bins |
| [uart](uart/) | 16x-oversampling UART | 108 checks, 0 errors, parity/framing injection caught |
| [ai-uvm-generator](ai-uvm-generator/) | Spec-to-UVM generator (Python) | 3/3 tests, 8 files/171 lines per DUT spec |
| [rtl-basics](rtl-basics/) | 8-bit ALU + 1011 detector | 7,523 checks, 0 errors |

All numbers are from actual Icarus Verilog 12.0 / Python runs;
per-project `sim.log` files contain the raw output. Reproduce with
`make sim` (or `make test`) inside each project.
