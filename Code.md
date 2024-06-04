Author: Alex Beeston

Work completed by: Alex Beeston

# Raspberry Pi Pico Code

This is the MicroPython code that is used on the Raspberry Pi Pico WH to run the final prototype. It takes the outputs from the sensors (as described in the [Hardware and Circuitry](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Hardware-and-Circuitry) page) and returns the magnitude of the accelerometer output, and the reading of the microphone on a scale of 0-10 which represents that range of noise readings that the microphone is capable of reading. The outputs are returned every 10ms. Calibration can be performed using calibration code at the bottom of this page.
```
from machine import Pin, I2C, ADC
import utime
import time

# I2C setup for accelerometer
i2c = I2C(1, scl=Pin(3), sda=Pin(2), freq=400000)

# ICM-20948 I2C address
ICM20948_ADDR = 0x68

# Register addresses from the datasheet
REG_PWR_MGMT_1 = 0x06
REG_ACCEL_XOUT_H = 0x2D

# Initialize the ICM-20948
i2c.writeto_mem(ICM20948_ADDR, REG_PWR_MGMT_1, bytearray([0x01]))

# Sensitivity for ±2g (assuming we are using ±2g)
SENSITIVITY = 16384

# Offsets measured during calibration
offset_x = 0.001  # Replace with actual offset values
offset_y = -0.023  # Replace with actual offset values
offset_z = 0.075  # Replace with actual offset values

# Setup ADC (Analog to Digital Converter) on GPIO 26 (Pin 31) for microphone
mic = ADC(Pin(26))

# Button setup
button = Pin(15, Pin.IN, Pin.PULL_UP)

# Variables to find the peak-to-peak amplitude of AUD output
sample_time = 10

def read_calibrated_accel():
    data = i2c.readfrom_mem(ICM20948_ADDR, REG_ACCEL_XOUT_H, 6)
    accel_x = (data[0] << 8 | data[1])
    accel_y = (data[2] << 8 | data[3])
    accel_z = (data[4] << 8 | data[5])
    
    if accel_x >= 32768:
        accel_x -= 65536
    if accel_y >= 32768:
        accel_y -= 65536
    if accel_z >= 32768:
        accel_z -= 65536

    accel_x_g = accel_x / SENSITIVITY - offset_x - 1
    accel_y_g = accel_y / SENSITIVITY - offset_y
    accel_z_g = accel_z / SENSITIVITY - offset_z
    mag = (accel_x_g ** 2 + accel_y_g ** 2 + accel_z_g ** 2) ** 0.5
    return mag

# Function to find the Peak-to-Peak Amplitude for microphone
def find_ptp_amp():
    start_time = time.ticks_ms()  # Start of sample window
    max_amp = 0
    min_amp = 65535  # 16-bit resolution of Pico ADC

    # Find the max and min of the mic output within the 50 ms timeframe
    while time.ticks_diff(time.ticks_ms(), start_time) < sample_time:
        mic_out = mic.read_u16() >> 4  # Convert 16-bit reading to 12-bit
        if mic_out < 4096:  # prevent erroneous readings
            if mic_out > max_amp:
                max_amp = mic_out  # save only the max reading
            elif mic_out < min_amp:
                min_amp = mic_out  # save only the min reading

    ptp_amp = max_amp - min_amp  # (max amp) - (min amp) = peak-to-peak amplitude
    mic_out_volts = (ptp_amp * 3.3) / 4096  # Convert ADC into voltage

    return ptp_amp

# Volume Unit Meter function: map the PTP amplitude to a volume unit between 0 and 10.
def vu_meter(mic_amp):
    # Adjust the minimum and maximum values based on your requirements
    min_val = 50   # Adjust this value based on the minimum expected amplitude
    max_val = 3000 # Adjust this value based on the maximum expected amplitude

    # Map the mic peak-to-peak amplitude to a volume unit between 0 and 10.
    # Amplitude is used instead of voltage to give a larger (and more accurate) range for the map function.
    fill = (mic_amp - min_val) * 10 / (max_val - min_val)
    fill = max(0, min(fill, 10))  # Ensure the value is within 0-10 range

    return fill

# Main loop with combined output
while True:
    # Check if the button is pressed
    if button.value() == 0:  # Button is pressed
        print("BUTTON_PRESSED")
        time.sleep(0.5)  # Wait for 1 second before checking again
    else:
        # Read accelerometer data
        mag = read_calibrated_accel()
        
        # Read microphone data
        mic_output = find_ptp_amp()
        vu_value = vu_meter(mic_output)
        
        # Print only the accelerometer magnitude and microphone volume unit
        print('{:.3f},{:.2f}'.format(mag, vu_value))
```

# Python Code

This is the Python code that can be run on a laptop to get the interface shown in the [Final Prototype](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Final-Prototype) page. The code plots a 1000 reading rolling mean and standard deviation of the accelerometer magnitude, as well as a 1000 reading rolling mean of the microphone output. The initial thresholds are set based off a standard type of concentrator, however the thresholds are adjusted when a button press input is received through the serial port.

```
import serial
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from collections import deque
import threading
import numpy as np

# Configure the serial port
serial_port = 'COM8'  # Change this to your serial port
baud_rate = 115200

try:
    ser = serial.Serial(serial_port, baud_rate, timeout=1)  # Add timeout
except serial.SerialException as e:
    print(f"Error opening serial port {serial_port}: {e}")
    exit()

# Initialize data containers
window_size = 200
acc_std_data = deque([0]*window_size, maxlen=window_size)
acc_mean_data = deque([0]*window_size, maxlen=window_size)
mic_mean_data = deque([0]*window_size, maxlen=window_size)
acc_buffer = deque([0]*1000, maxlen=1000)
mic_buffer = deque([0]*1000, maxlen=1000)

buffer = deque(maxlen=1000)  # Buffer to store incoming data

# Initial guesses for thresholds
acc_mean_threshold = 0.04
acc_std_threshold = 0.02
mic_mean_threshold = 1.5

# Flag to indicate if we are recording new threshold values
recording_thresholds = False
recording_count = 0

def read_from_serial():
    while True:
        try:
            line = ser.readline().decode('utf-8').strip()
            if line:
                buffer.append(line)
        except serial.SerialException as e:
            print(f"Serial error: {e}")
            break

# Start the serial reading thread
thread = threading.Thread(target=read_from_serial)
thread.daemon = True
thread.start()

# Initialize the plot
fig, (ax1, ax2, ax3) = plt.subplots(3, 1, figsize=(10, 12))
line1, = ax1.plot(range(window_size), acc_std_data, label='Accelerometer Standard Deviation')
line2, = ax2.plot(range(window_size), acc_mean_data, label='Accelerometer Mean')
line3, = ax3.plot(range(window_size), mic_mean_data, label='Microphone Mean')
std_line = ax1.axhline(y=acc_std_threshold, color='r', linestyle='--', label='Accelerometer Std Dev Threshold')
mean_line = ax2.axhline(y=acc_mean_threshold, color='r', linestyle='--', label='Accelerometer Mean Threshold')
mic_line = ax3.axhline(y=mic_mean_threshold, color='r', linestyle='--', label='Microphone Mean Threshold')
ax1.legend(loc='upper left')
ax1.set_ylim(0, 0.1)  # Adjust the limits according to expected std dev range
ax2.legend(loc='upper left')
ax2.set_ylim(0, 0.2)  # Adjust the limits according to your expected mean range
ax3.legend(loc='upper left')
ax3.set_ylim(0, 2)  # Adjust the limits according to your expected mic mean range

def update(frame):
    global recording_thresholds, recording_count, acc_mean_threshold, acc_std_threshold, mic_mean_threshold
    while buffer:
        line = buffer.popleft()
        
        if line == "BUTTON_PRESSED":
            recording_thresholds = True
            recording_count = 0
            fig.patch.set_facecolor('orange')
            acc_buffer.clear()
            mic_buffer.clear()
            continue

        try:
            mag, vu_value = map(float, line.split(','))
            acc_buffer.append(mag)
            mic_buffer.append(vu_value)

            if recording_thresholds:
                recording_count += 1
                if recording_count >= 1000:
                    acc_mean_threshold = 0.9 * np.mean(acc_buffer)
                    acc_std_threshold = 0.9 * np.std(acc_buffer)
                    mic_mean_threshold = 0.9 * np.mean(mic_buffer)
                    recording_thresholds = False
                    fig.patch.set_facecolor('white')
                    # Update the threshold lines on the plot
                    std_line.set_ydata([acc_std_threshold] * window_size)
                    mean_line.set_ydata([acc_mean_threshold] * window_size)
                    mic_line.set_ydata([mic_mean_threshold] * window_size)
                    
            else:
                if len(acc_buffer) >= 1000:
                    acc_std = np.std(acc_buffer)
                    acc_mean = np.mean(acc_buffer)
                    mic_mean = np.mean(mic_buffer)

                    acc_std_data.append(acc_std)
                    acc_mean_data.append(acc_mean)
                    mic_mean_data.append(mic_mean)

                    line1.set_ydata(acc_std_data)
                    line2.set_ydata(acc_mean_data)
                    line3.set_ydata(mic_mean_data)

                    # Change background color based on condition
                    if acc_mean > acc_mean_threshold and acc_std > acc_std_threshold and mic_mean > mic_mean_threshold:
                        fig.patch.set_facecolor('green')
                    else:
                        fig.patch.set_facecolor('red')
        except ValueError:
            print("Invalid line received")

    return line1, line2, line3, std_line, mean_line, mic_line

# Use a higher interval to give the system more time to update
ani = animation.FuncAnimation(fig, update, interval=50)  # Update every 50 ms
plt.show()

# Close the serial port when done
ser.close()
```

# Calibration Code

This code is used to adjust the offsets seen in the Raspberry Pi Pico MicroPython code. It runs for 1000 readings and calculates the mean of the x, y and z components of the accelerometer output.

```
# reads 10s of accelerometer output to calculate the offset
# makes no assumptions about the orientation of the accelerometer
# check any other code to see if a value of 1 is being subtracted from the z component to remove the effect of gravity already
# these outputs can be put into the offset section of any pico code relating to the accelerometer

from machine import Pin, I2C
import utime

# I2C setup for accelerometer
i2c = I2C(1, scl=Pin(3), sda=Pin(2), freq=400000)

# ICM-20948 I2C address
ICM20948_ADDR = 0x68

# Register addresses from the datasheet
REG_PWR_MGMT_1 = 0x06
REG_ACCEL_XOUT_H = 0x2D

# Initialize the ICM-20948
i2c.writeto_mem(ICM20948_ADDR, REG_PWR_MGMT_1, bytearray([0x01]))

# Sensitivity for ±2g (assuming we are using ±2g)
SENSITIVITY = 16384

def read_calibrated_accel():
    data = i2c.readfrom_mem(ICM20948_ADDR, REG_ACCEL_XOUT_H, 6)
    accel_x = (data[0] << 8 | data[1])
    accel_y = (data[2] << 8 | data[3])
    accel_z = (data[4] << 8 | data[5])
    
    if accel_x >= 32768:
        accel_x -= 65536
    if accel_y >= 32768:
        accel_y -= 65536
    if accel_z >= 32768:
        accel_z -= 65536

    accel_x_g = accel_x / SENSITIVITY 
    accel_y_g = accel_y / SENSITIVITY
    accel_z_g = accel_z / SENSITIVITY
    return accel_x_g, accel_y_g, accel_z_g

# Number of readings to average
num_readings = 1000

# Initialize sums for averaging
sum_accel_x = 0
sum_accel_y = 0
sum_accel_z = 0

# Main loop for collecting readings
for _ in range(num_readings):
    accel_x_g, accel_y_g, accel_z_g = read_calibrated_accel()
    sum_accel_x += accel_x_g
    sum_accel_y += accel_y_g
    sum_accel_z += accel_z_g
    utime.sleep_ms(10)  # delay between readings to simulate the original sampling rate

# Calculate averages
avg_accel_x = sum_accel_x / num_readings
avg_accel_y = sum_accel_y / num_readings
avg_accel_z = sum_accel_z / num_readings

# Print the average values
print('Average Acceleration Values:')
print('X: {:.3f} g'.format(avg_accel_x))
print('Y: {:.3f} g'.format(avg_accel_y))
print('Z: {:.3f} g'.format(avg_accel_z))
```