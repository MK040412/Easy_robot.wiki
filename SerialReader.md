# SerialReader.cs

This script reads and parses data from a serial port, typically connected to an Arduino-based remote control. It runs in a separate thread to avoid blocking the main game loop and includes features like automatic port detection and reconnection.

## Public Variables

- `public ControlUnit CU`: A reference to the `ControlUnit` script, which will receive the parsed data from the remote control.
- `public string portName`: The name of the serial port to connect to (e.g., "COM3" or "/dev/ttyACM0"). If `autoDetectPort` is true, this will be ignored.
- `public int baudRate`: The baud rate for the serial communication.
- `public bool autoOpenOnStart`: If true, the script will automatically start the serial reader when the game starts.
- `public bool autoReconnect`: If true, the script will attempt to reconnect if the serial connection is lost.
- `public bool autoDetectPort`: If true, the script will automatically scan for a valid Arduino port instead of using `portName`.
- `public int portOpenResetWaitMs`: The time to wait in milliseconds after opening the serial port to allow the Arduino to reset.
- `public int scanPerPortProbePackets`: The number of valid packets to look for on each port during the auto-detection phase.

## Public Properties (Read-Only)

- `public ushort j1x`, `j1y`, `j2x`, `j2y`: Raw ADC values (0-1023) for the two joysticks.
- `public ushort pot1`, `pot2`: Raw ADC values (0-1023) for the two potentiometers.
- `public bool button1` to `button5`: The state of the five buttons (true if pressed).
- `public int packetsPerSecond`: The number of packets received per second.
- `public int checksumErrors`: The number of packets with checksum errors.
- `public int framingErrors`: The number of packets with framing errors.
- `public string connectedPort`: The name of the currently connected serial port.

## Methods

- `public void StartWorker()`: Starts the serial reader thread.
- `public void StopWorker()`: Stops the serial reader thread and closes the serial port.

## Private Methods

- `void RxLoop()`: The main loop of the serial reader thread. It continuously reads data from the serial port, parses it, and updates the public properties.
- `void EnsurePortOpenWithAutoDetect()`: This method ensures that the serial port is open. If `autoDetectPort` is true, it will scan for a valid Arduino port.
- `void OpenPort(string p)`: Opens the specified serial port.
- `bool TryOpenAndValidate(string p)`: Tries to open the specified port and validates that it is a valid Arduino by looking for the correct packet structure.
- `void SafeClosePort()`: Closes the serial port safely.
- `static int SafeReadByte(SerialPort sp)`: Reads a single byte from the serial port with a timeout.
- `static bool ReadExact(SerialPort sp, byte[] buffer, int offset, int count, int perReadTimeoutMs)`: Reads a specified number of bytes from the serial port with a timeout.