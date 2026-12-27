**4-Bit ALU Design — Logisim Evolution**

A modular 4-bit Arithmetic Logic Unit (ALU) built in Logisim Evolution. It performs 36 operations across five categories, selected by a 6-bit opcode.

<img width="1322" height="777" alt="image" src="https://github.com/user-attachments/assets/75cd2f16-cb59-4457-9c2a-ecce88748515" />

Features
Arithmetic, logical, comparison, shift/rotate and bitwise operations
Signed comparison
Logical and arithmetic shifts, rotate, and rotate through carry
Modular circuit design with opcode-based control
Carry, overflow, auxiliary carry, zero, negative, parity and test flags
Circuits
Circuit	Responsibility
ALU_TOP	Top-level integration and result selection
OP_DECODER	Opcode decoding and control signals
ALU_ARITH	Arithmetic operations
ALU_LOGICAL	Boolean logic operations
ALU_COMPARE	Signed comparison
ALU_SHIFT	Logical and arithmetic shifts, rotation
ALU_ROTATE_CARRY	Rotate through carry
ALU_BITWISE	Bit manipulation
ALU_EXE Final input and output integrated at one page

OP_CODE ──► OP_DECODER ──► control signals
                               │
A, B, DATA, SHAMT, C_IN ──►    ▼
        ┌───────┬─────────┬───────┬─────────┬─────────┐
        │ ARITH │ LOGICAL │ SHIFT │ BITWISE │ COMPARE │
        └───┬───┴────┬────┴───┬───┴────┬────┴────┬────┘
            └────────┴───┬────┴────────┘         │
                    Result MUX                   │
                         │                       │
                      RESULT                CMP_RESULT
Inputs and Outputs
Input	Width	Description
A, B	4	Operands
DATA	4	Source data for INSERT
OP_CODE	6	Operation selection
SHAMT	2	Shift amount (0 to 3)
C_IN	1	Carry input
Output	Width	Description
RESULT	4	Main result
CMP_RESULT	1	Comparison result
C_OUT	1	Carry from adder or shifter
V	1	Signed overflow
AC	1	Auxiliary carry
FLAG	1	1 if TEST finds a nonzero A & B
ZERO_FLAG	1	1 if RESULT is 0000
NEG	1	Most significant bit of RESULT
PARITY	1	1 if RESULT has an odd number of ones

Notes

For compare opcodes, RESULT is 0000 and the answer is on CMP_RESULT.
V and AC are meaningful only for arithmetic operations.
For SUB, C_OUT = 1 means no borrow. SBB treats C_IN = 1 as a borrow.
Opcode Format
Bits	Purpose
[5:4]	Functional unit
[3]	Logical (0) or Compare (1) when [5:4] = 01
[2:0]	Operation within the unit

Bit 3 is ignored by the other units; keep it 0.

Arithmetic (00)
OP_CODE	Hex	Operation	Function
000000	00	ADD	A + B
000001	01	SUB	A − B
000010	02	ADC	A + B + C_IN
000011	03	SBB	A − B − C_IN
000100	04	INC	A + 1
000101	05	DEC	A − 1
000110	06	NEG	−A (two's complement)
000111	07	Reserved	A + B
Logical (01, bit 3 = 0)
OP_CODE	Hex	Operation	Function
010000	10	AND	A & B
010001	11	NAND	~(A & B)
010010	12	OR	A | B
010011	13	NOR	~(A | B)
010100	14	XOR	A ^ B
010101	15	XNOR	~(A ^ B)
010110	16	PASS A	A
010111	17	NOT A	~A
Compare (01, bit 3 = 1)

Operands are treated as signed 4-bit values.

OP_CODE	Hex	Operation	CMP_RESULT is 1 when
011000	18	EQ	A = B
011001	19	NE	A ≠ B
011010	1A	GT	A > B
011011	1B	LT	A < B
011100	1C	GE	A ≥ B
011101	1D	LE	A ≤ B
011110	1E	Reserved	Never
011111	1F	Reserved	Never
Shift and Rotate (10)

OP_CODE[2:1] sets the mode, OP_CODE[0] sets the direction (0 = left, 1 = right), and SHAMT sets the number of positions.

OP_CODE	Hex	Operation	Function
100000	20	LSL	Shift left, fill with 0
100001	21	LSR	Shift right, fill with 0
100010	22	ASL	Arithmetic shift left
100011	23	ASR	Shift right, keep sign bit
100100	24	ROL	Rotate left
100101	25	ROR	Rotate right
100110	26	RCL	Rotate left through carry
100111	27	RCR	Rotate right through carry
Bitwise (11)
OP_CODE	Hex	Operation	Function
110000	30	SET	A | B
110001	31	CLEAR	A & ~B
110010	32	TOGGLE	A ^ B
110011	33	TEST	A & B, sets FLAG
110100	34	MASK	A & B
110101	35	EXTRACT	A & B
110110	36	INSERT	(A & ~B) | (DATA & B)
110111	37	Reserved	0000
**How to Run**
Install Logisim Evolution (built with v5.1.0).
Open ALU.circ and select ALU_TOP.
Enable simulation and set the inputs.

Example: A = 0101, B = 0011, OP_CODE = 000000 gives RESULT = 1000.

Project Status

Design complete. Verification of all 36 operations is in progress.

**Learning Outcomes**
Combinational logic and multiplexer-based selection
Opcode decoding and control signal generation
Two's-complement arithmetic, carry and overflow
Barrel shifting and rotation through carry
Modular design, integration and debugging
**Future Scope**
Extend to 8 or 16 bits
Add registers and a control unit
Integrate RAM and ROM to build a simple processor
