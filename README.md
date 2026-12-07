<div align="center">

<img src="docs/banner.svg?v=1" alt="Cora Z7 DMA ADC - ADC capture and DMA streaming on PetaLinux" width="100%">

<img src="docs/assets/badges.svg?v=1" alt="Cora Z7, Zynq-7000, PetaLinux, Verilog, Python">

</div>

---

<img src="docs/assets/h-overview.svg?v=1" alt="Overview" width="100%">

**Cora Z7 DMA ADC** captures an analog signal with a **Digilent Pmod AD1** connected to a **Cora Z7**, moves the samples to DDR memory with an **AXI DMA**, and sends them to a PC over TCP using Python scripts that run on **PetaLinux**. On the PC, a Python server plots the capture.

It was my first project with PetaLinux, and it became the base for my later work.

- **2-channel ADC** read through the Pmod AD1, with a configurable serial clock divider.
- **AXI-Stream path in the FPGA** with a TLAST generator, so the packet length is set from Linux.
- **Stream multiplexer** with four inputs, selected from Linux through AXI GPIO.
- **Optional FFT path** with a magnitude block, in a separate hardware export.
- **Capture and transfer from Python** on PetaLinux, using GPIO and `/dev/mem` to control the hardware.

<img src="docs/assets/h-how.svg?v=1" alt="How it works" width="100%">

<img src="docs/assets/architecture.svg?v=1" alt="Cora Z7 architecture, from the Pmod AD1 to the Python server on the PC" width="100%">

The ADC interface in the FPGA generates the serial clock and chip select of the Pmod AD1, reads its two channels and packs them in 32-bit words. The TLAST generator cuts the stream in packets, and the multiplexer selects which source goes to the AXI DMA. The DMA writes a 16 KB buffer to a fixed DDR address.

On PetaLinux, `dma_capture.py` sets the GPIOs, starts the DMA and waits for it to finish. Then `dma_send.py` reads the buffer from DDR and sends it to the PC, where `dma_server.py` prints the samples and plots them.

<img src="docs/assets/h-hardware.svg?v=1" alt="Hardware" width="100%">

| Block | Implementation |
|---|---|
| Board | Digilent Cora Z7-07S (Zynq-7000, XC7Z007S) |
| ADC | Digilent Pmod AD1, two channels, 16-bit frames |
| Logic clock | About 160 MHz (timing constraint) |
| Streaming | AXI-Stream, 4-input multiplexer, TLAST generator |
| Transfer | AXI DMA, S2MM channel to DDR, 16 KB per capture |
| Control | AXI GPIO from Linux: channel, clock divider, enable, packet length, FFT configuration |
| Network | Ethernet, TCP to the PC on port 5001 |

<p align="center">
  <img src="docs/photos/board-top.jpg?v=1" alt="Cora Z7 board, top view" width="100%">
</p>

<p align="center">
  <img src="docs/photos/board-powered.jpg?v=1" alt="Cora Z7 powered, with Ethernet and USB connected" width="32%">
  <img src="docs/photos/board-bottom.jpg?v=1" alt="Cora Z7 board, bottom view" width="64%">
</p>

<img src="docs/assets/h-software.svg?v=1" alt="Software" width="100%">

| File | What it does |
|---|---|
| [`dma_capture.py`](software/python/dma_capture.py) | Sets the GPIOs (channel, divider, enable, packet length, FFT), starts the DMA and signals when the data is in DDR |
| [`dma_send.py`](software/python/dma_send.py) | Waits for the capture, reads the buffer from DDR and sends it over TCP |
| [`dma_server.py`](software/python/dma_server.py) | TCP server for the PC: receives the buffer, prints the samples and plots them |
| [`gpio_demo.py`](software/python/gpio_demo.py) | Test of the board LEDs and buttons through GPIO |
| [`dma_buffer.ko`](petalinux) | Kernel module for the DMA buffer, built for the kernel of the PetaLinux project |

The hardware is in `vivado`: the Verilog modules (ADC interface, TLAST generator, stream multiplexer and magnitude block), the constraints and the hardware exports (`.xsa`). `design_zynq_wrapper_fft.xsa` is the version with the FFT.

<img src="docs/assets/h-start.svg?v=1" alt="Getting started" width="100%">

**1. Hardware.** Use one of the `.xsa` files of the [`vivado`](vivado) folder as the hardware description of a PetaLinux project for the Cora Z7, and load the kernel module `petalinux/dma_buffer.ko` on the board.

**2. PC.** Start the server first. It needs Python with NumPy and Matplotlib:

```
python software/python/dma_server.py
```

**3. Board.** Copy the scripts to the Cora Z7. Run the capture, and then send the buffer to the IP address of the PC:

```
python3 dma_capture.py --mux_select 0 --length_tlast 4096
python3 dma_send.py --host <PC_IP_ADDRESS>
```

`dma_send.py` waits up to 15 seconds for the capture to finish. The scripts use `/dev/mem`, so they must run as root.

<img src="docs/assets/h-structure.svg?v=1" alt="Repository structure" width="100%">

```
docs/                  Banner, section headers, diagram and photos
petalinux/             Kernel module (dma_buffer.ko)
software/python/       Capture, send and server scripts, GPIO demo
vivado/
├── src/               Verilog modules
├── tcl/               Constraints and project scripts
└── *.xsa              Hardware exports
```

The Vivado project folder is not published; the hardware is rebuilt from the sources and the `.xsa` exports.

**License:** to be defined. Until then, all rights reserved.

---

<div align="center">

Made by <a href="https://github.com/yafhers"><b>Yafhers Mendoza</b></a> · Electronic Engineer · FPGA · PCB Design · Embedded Systems

</div>
