# Hoverboard ClassyWalk 2 (Gen 2.1.20) - RadioMaster XR1-2400 UART Control Firmware

This firmware converts the Classy Walk 2 hoverboard (GD32F130 MCU) to be controlled via UART from a RadioMaster XR1-2400 ExpressLRS receiver, disabling integrated sensor input while keeping hall sensors for motor commutation.

## Hardware Specifications

- **Hoverboard:** Classy Walk 2 / Gen 2.1.20
- **MCU:** GD32F130C8
- **Remote:** RadioMaster XR1-2400 (ExpressLRS)
- **Control Protocol:** ExpressLRS UART (115200 baud)
- **Motor Control:** BLDC Sine PWM
- **Commutation:** Hall sensors (kept functional)
- **Input Control:** UART channels from RadioMaster RX

## Key Changes from Stock Firmware

1. **UART Control Enabled** - Replaced IMU/accelerometer sensor input with UART data from RadioMaster RX
2. **ExpressLRS Protocol** - Parses channel data at 115200 baud
3. **Channel Mapping:**
   - **Channel 1 (Throttle/TX stick)** → Left motor speed
   - **Channel 2 (Steering/RX stick)** → Right motor speed
4. **Hall Sensors Preserved** - Still used for motor commutation (not control input)
5. **Failsafe Built-in** - Motors stop if UART connection lost for >500ms

## UART Wiring (GD32F130)

| Pin | Function | Connection |
|-----|----------|--------------|
| PB10 | UART0_RX | RadioMaster RX TX |
| PB11 | UART0_TX | RadioMaster RX RX (optional, for telemetry) |
| GND | Ground | RadioMaster RX GND |

**Note:** Use UART0 (PB6/PB7 or PB10/PB11) configured in `config.h`

## Building the Firmware

### Method 1: Keil µVision 6 (Recommended)

1. Open `HoverBoardGigaDevice/Hoverboard.uvprojx`
2. Select target: **GD32F130** (right side dropdown)
3. Build: **Project → Build**
4. Output: `HoverBoardGigaDevice/Objects/Hoverboard.bin`

### Method 2: PlatformIO

```bash
cd HoverBoardGigaDevice
pio run -e GD32F130
