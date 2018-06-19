# 64*64 Matrix-Vector Multiplier

## Introduction to term project #1
1. Matrix and vector multiplication
![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/MV_multiplier.png)

2. Design
* Block Design

![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/Design.png)

* Finite State Machine

![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/FSM.png)

* PE controller

![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/PE_controller.png)

* Processing Element

![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/PE.png)

3. Data format
* Input: 16-bit precision fixed point
![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/fixedpoint.png)

* Output: 32-bit precision fixed point
![](https://github.com/his4000/FPGA_Matrix_Multiplier/blob/master/Image/output.png)

## Optimization Techniques
1. 8-bit precision fixed point
* Change 16-bit precision fixed point to 8-bit precision fixed point
* Utilizing memory bandwidth
* There are some overhead to change 16-bit fixed point to 8-bit fixed point

2. Pipelining
* Load vector values in LOAD state
* Load 4 matrix values(4 Bytes) per 1 loading and Calculate simultaneously in CALC state

3. DMA
* Using DMA technique instead of using memory-mapped I/O

## Performance
1. 16-bit floating point
* No optimization
* Only parallel calculation using 64 PEs
* FPGA execution time: 100 usec
* Off-chip memory communication time: 875 usec
* ****Total: 975 usec

2. 16-bit fixed point
* No pipelining
* No DMA
* FPGA execution time: 129 usec
* Off-chip memory communication time: 196 usec
* ****Total: 325 usec

3. 8-bit fixed point
* Full optimization
* FPGA execution time: 22 usec
* Change 16-bit to 8-bit overhead: 42 usec
* DMA time: 74 usec
* Off-chip memory communication time: 13 usec
* ****Total: 151 usec