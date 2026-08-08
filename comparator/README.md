# 2-bit Comparator Using Verilog

## 📌 Project Overview

This project implements a **2-bit Digital Comparator** using Verilog HDL.

A digital comparator is a combinational logic circuit that compares two binary numbers and determines whether:

* A is greater than B
* A is equal to B
* A is less than B

This project uses two 2-bit binary inputs, `A` and `B`.

## 🔹 Inputs and Outputs

### Inputs

* `A[1:0]` – 2-bit binary input A
* `B[1:0]` – 2-bit binary input B

### Outputs

* `A_greater_B` – HIGH when A > B
* `A_equal_B` – HIGH when A = B
* `A_less_B` – HIGH when A < B

## 🔹 Truth Table

| A  | B  | A > B | A = B | A < B |
| -- | -- | ----: | ----: | ----: |
| 00 | 00 |     0 |     1 |     0 |
| 00 | 01 |     0 |     0 |     1 |
| 00 | 10 |     0 |     0 |     1 |
| 00 | 11 |     0 |     0 |     1 |
| 01 | 00 |     1 |     0 |     0 |
| 01 | 01 |     0 |     1 |     0 |
| 01 | 10 |     0 |     0 |     1 |
| 01 | 11 |     0 |     0 |     1 |
| 10 | 00 |     1 |     0 |     0 |
| 10 | 01 |     1 |     0 |     0 |
| 10 | 10 |     0 |     1 |     0 |
| 10 | 11 |     0 |     0 |     1 |
| 11 | 00 |     1 |     0 |     0 |
| 11 | 01 |     1 |     0 |     0 |
| 11 | 10 |     1 |     0 |     0 |
| 11 | 11 |     0 |     1 |     0 |

## 🛠️ Technologies Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## 📂 Project Structure

```text
2-bit-comparator-verilog/
│
├── README.md
├── src/
│   └── comparator_2bit.v
├── testbench/
│   └── tb_comparator_2bit.v
└── simulation/
    └── waveform.png
```

## 💻 Design Description

The comparator uses combinational logic to compare the two binary inputs.

For example:

```text
A = 11
B = 01
```

Since decimal 3 is greater than decimal 1:

```text
A_greater_B = 1
A_equal_B   = 0
A_less_B    = 0
```

Another example:

```text
A = 01
B = 10
```

Since decimal 1 is less than decimal 2:

```text
A_greater_B = 0
A_equal_B   = 0
A_less_B    = 1
```

## 🧪 Testbench

The testbench checks different combinations of A and B.

It verifies:

* A greater than B
* A equal to B
* A less than B

The testbench is located at:

```text
testbench/tb_comparator_2bit.v
```

## ▶️ Simulation Using Icarus Verilog

Compile the Verilog design and testbench:

```bash
iverilog -o comparator_sim src/comparator_2bit.v testbench/tb_comparator_2bit.v
```

Run the simulation:

```bash
vvp comparator_sim
```

The simulation generates:

```text
comparator.vcd
```

## 📊 View Waveform Using GTKWave

Run:

```bash
gtkwave comparator.vcd
```

Add these signals to the waveform:

```text
A
B
A_greater_B
A_equal_B
A_less_B
```

Take a screenshot of the waveform and save it as:

```text
simulation/waveform.png
```

## 📋 Expected Simulation Output

```text
Time=0  | A=00 | B=00 | A>B=0 | A=B=1 | A<B=0
Time=10 | A=01 | B=10 | A>B=0 | A=B=0 | A<B=1
Time=20 | A=11 | B=01 | A>B=1 | A=B=0 | A<B=0
Time=30 | A=10 | B=10 | A>B=0 | A=B=1 | A<B=0
Time=40 | A=00 | B=11 | A>B=0 | A=B=0 | A<B=1
Time=50 | A=10 | B=01 | A>B=1 | A=B=0 | A<B=0
```

## 🎯 Applications

Digital comparators are used in:

* Digital processors
* Arithmetic circuits
* Control systems
* Address comparison
* Sorting circuits
* Memory systems
* Digital measurement systems

## 📚 Learning Outcomes

This project demonstrates:

* Combinational logic design
* Binary number comparison
* Verilog HDL
* `if-else` statements
* Testbench development
* Simulation
* GTKWave waveform analysis
* GitHub project organization

## 👩‍💻 Author

**Honey Praveena**

## 📄 License

This project is created for educational and academic purposes.
