# 3-Bit Sequential Counter (6 → 1 → 5 → 0 → 4 → 7)

A synchronous 3-bit counter built with **D flip-flops** that cycles through the custom, non-binary sequence **6, 1, 5, 0, 4, 7** and repeats (Phase 2 of a DSD course project). It is implemented in Logisim, on a breadboard, in TinkerCad, and in Verilog.

## Counting Sequence

| State | Binary |
|-------|--------|
| 6 | 110 |
| 1 | 001 |
| 5 | 101 |
| 0 | 000 |
| 4 | 100 |
| 7 | 111 |
| → back to 6 | |

States 2 and 3 are unused and treated as don't-care conditions in the K-maps.

## Design Steps
1. **State diagram:** six states, one transition per clock pulse.
2. **State table:** present state, next state, and the D flip-flop inputs (D0, D1, D2).
3. **Karnaugh maps:** simplify each D input using the unused states as don't-cares.
4. **Logic implementation:** AND/OR gates feed the D inputs of three D flip-flops sharing one clock.
5. **Verification:** Logisim, TinkerCad, Verilog (ModelSim), and a physical breadboard build.

## Implementations

### Logisim
Three D flip-flops hold the present state (Q2, Q1, Q0). Combinational logic from the simplified equations drives the D inputs. All flip-flops share one clock, so the counter is fully synchronous, and the state is shown on a 7-segment display.

### TinkerCad
Breadboard simulation using 74HC74 (D flip-flops), 74HC08 (AND), 74HC32 (OR), and a 555 timer as the clock source.

### Verilog
`sequence_counter` is a 3-bit synchronous counter with asynchronous reset to state 6. Unused states (2 and 3) return to 6 via the `default` case so the counter can't get stuck.

```verilog
module sequence_counter (
    input clk,          // 1 Hz clock signal
    input reset,        // Reset button
    output reg [2:0] Q  // 3-bit output (Q2, Q1, Q0)
);

    always @(posedge clk or posedge reset) begin
        if (reset) begin
            Q <= 3'b110;            // start of sequence (6)
        end else begin
            case (Q)
                3'b110: Q <= 3'b001; // 6 -> 1
                3'b001: Q <= 3'b101; // 1 -> 5
                3'b101: Q <= 3'b000; // 5 -> 0
                3'b000: Q <= 3'b100; // 0 -> 4
                3'b100: Q <= 3'b111; // 4 -> 7
                3'b111: Q <= 3'b110; // 7 -> 6
                default: Q <= 3'b110; // unused states (2, 3)
            endcase
        end
    end

endmodule
```

### Hardware
Built on breadboards with a 7-segment display showing the current count.

## Repository Contents
| Path | Description |
|------|-------------|
| `logisim/3-bit_sequential_counter.circ` | Logisim circuit |
| `verilog/sequence_counter.v` | Verilog module |
| `docs/Phase_2_project.pdf` | Project presentation with state diagram, tables, K-maps, and screenshots |

## How to Run
- **Logisim:** open the `.circ` file, enable the clock (Simulate → Ticks Enabled), and watch the sequence on the display.
- **Verilog:** compile `sequence_counter.v` in ModelSim (or any simulator) with a testbench that toggles `clk` and pulses `reset`.

## Tools
Logisim · TinkerCad · Verilog / ModelSim (Intel FPGA Starter Edition 10.5b) · breadboard hardware

## Team
- Nayera (24-101495)
- Hams Said (24-101485)
- Ahmed Hisham (24-101510)

*Computer Systems, GCSE Computer Science*
