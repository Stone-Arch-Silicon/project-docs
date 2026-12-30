# Touch Synthesizer

The Touch Synthesizer is a mixed-signal ASIC project that converts capacitive touch inputs into musical notes. The project combines analog circuitry and digital logic to detect touch, determine the corresponding note, and generate an audio output.

## Overview

The project is divided into several analog and digital functional blocks.

### Analog Blocks
- Relaxation oscillator
- Buffer

### Digital Blocks
- Frequency counter
- Filtering
- Baseline comparison
- Intensity thresholding
- Note mapping
- Digital audio generator
- PWM audio output

The system detects changes in capacitance through changes in oscillator frequency. The digital circuitry processes these changes and generates an appropriate musical note.

### Project Status

Currently in the development stage, with individual functional blocks being designed and tested.

## Prerequisites

- Basic knowledge of analog and digital circuits
- Verilog
- ASIC design fundamentals
- Git and GitHub

## Steps

1. Clone the project repository.
2. Explore the analog, RTL, and testbench directories.
3. Review the individual functional blocks.
4. Develop and test each block.
5. Integrate the blocks into the complete system.

```bash
git clone https://github.com/Awan0888/asic-touchsynth.git
```

### Repository

[Touch Synthesizer GitHub Repository](https://github.com/Awan0888/asic-touchsynth)

## Results

| **Metric** | **Value** |
| ---------- | --------- |
| Project type | Mixed-signal ASIC |
| Current stage | Development |
| Digital design language | Verilog |
| Application | Capacitive touch musical synthesizer |
| Code repository | [asic-touchsynth](https://github.com/Awan0888/asic-touchsynth) |

## Checklist

- [ ] Complete relaxation oscillator
- [ ] Complete frequency counter
- [ ] Implement filtering
- [ ] Implement baseline comparison
- [ ] Implement intensity thresholding
- [ ] Implement note mapping
- [ ] Implement digital audio generator
- [ ] Implement PWM audio output
- [ ] Integrate analog and digital blocks
- [ ] Complete system-level verification

---

*Questions? Ask in the network Discord.*
