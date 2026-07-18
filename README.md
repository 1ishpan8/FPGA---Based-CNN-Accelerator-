# FPGA Based CNN Accelerator 
* Designed and implemented a fully custom RTL-based CNN accelerator in Verilog on AMD Kria KV260 (Zynq UltraScale+) FPGA, achieving 98% classification accuracy on MNIST with ~8.85 µs/image inference latency — approximately 150× faster than CPU-based Python inference.
* Architected a 6-stage pipelined datapath with parallel MAC arrays (200 DSPs), 8-bit fixed-point quantization, AXI-Stream interface, and fused MaxPool+ReLU modules, utilizing only 17.5 percent LUTs and 16 percent DSPs while meeting all timing constraints at 113 MHz in Vivado.
