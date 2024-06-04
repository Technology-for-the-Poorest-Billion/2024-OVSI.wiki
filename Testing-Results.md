Author: Alex Beeston

Work completed by: Alex Beeston and Harry Antill

# Accelerometer Testing

In order to test the robustness of the accelerometer sensor we recorded the accelerometer output over a range of different tests:
- measuring the output when the sensor is on a concentrator and the concentrator is running
- measuring the output when the sensor is on a concentrator and the concentrator is turned off
- measuring the output when the concentrator is turned off, but another concentrator is running and making direct contact
- measuring the output when the concentrator is turned off, but another concentrator is running 10cm away
- measuring the output when the concentrator is turned off but there is external noise from walking, talking, rolling a trolley and other noises from the Dyson Centre workshop
- measuring the output when the concentrator is turned off, but it has been left on an uneven slope

Each of these tests were performed firstly with the accelerometer on the black oxygen concentrator and using the blue concentrator to make noise in the other tests. Then they were performed with the accelerometer on the blue concentrator and the black concentrator was used to make noise. The exact models of the two concentrators can be found in the [Hardware and Circuitry](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Hardware-and-Circuitry) page.

In order to present the results, a 1000 reading (i.e. roughly 10 seconds) rolling mean and standard deviation were recorded throughout the duration of the 120 second test. In order to assess how well these measures can determine whether or not the concentrator is turned on or off, the charts below show the smallest readings of mean and standard deviation that were recorded over the duration of the test for the 'concentrator on' case, and then the largest readings of mean and standard deviation for the other noisy test cases.

It is clear from Figure 1 that the magnitude of the vibrations of the black concentrator are large enough to make it very robust against other noise. In all cases the mean and standard deviation during the 'on' case were significantly larger than any of the other test cases, and as such it is simple for the sensor to use these measures to determine when the concentrator is on or off.

[[https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/3.%20final_output/5_testing_results/assets/Black_tests.png]]

**Figure 1:** Bar chart from the testing performed on the black concentrator.

However, the Figure 2 below tells a different story. The blue EverFlo concentrator is significantly more quiet - 43dB rather than 69dB for the black one. The most common concentrators used in the target market are 40-50dB, so this is more indicative of the results we would expect to see during service. Here the results show that the mean and standard deviation for the noise test cases can be of a similar or greater magnitude than the baseline-on case. This makes detection more difficult. Having the powerful black concentrator turned on next to the blue concentrator gives readings of comparable value as when the blue concentrator is running, and so this could give false readings. Furthermore, uneven ground gives large readings for the magnitude, so any unexpected placement of the concentrator could give false readings. Also, the standard deviation for the concentrator off and no noise test was much larger than expected, and after further analysis this was due to just a few larger readings over the course of the test, which shows the ability of short knocks or impacts to the concentrator to spike the standard deviation reading.

[[https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/3.%20final_output/5_testing_results/assets/Blue_tests.png]]

**Figure 2:** Bar chart from the testing performed on the blue concentrator.  

Figure 3 shows the readings from the tests performed on the two oxygen concentrators placed next to each other for easy comparison. This shows that any strongly vibrating machinery placed nearby to the blue concentrator could result in false readings, whereas for the black concentrator it is much easier to differentiate the on and off state.

[[https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/3.%20final_output/5_testing_results/assets/Blue_and_black_comparison.png]]

**Figure 3:** Bar chart comparing the data between the black and blue concentrator tests.

# Microphone Testing

In order to test the robustness of the microphone sensor we recorded the output over a range of different tests:
- measuring the output when the sensor is on a concentrator and the concentrator is running
- measuring the output when the sensor is on a concentrator and the concentrator is turned off
- measuring the output when the concentrator is turned off, but another concentrator is running 10cm away
- measuring the output when the concentrator is turned off but there is noise from talking, walking, knocks to the concentrator and random noise from the Dyson Centre workshop

Having performed the accelerometer testing, it was clear from the large magnitude of vibrations and high noise level from the black concentrator, that it would be the blue concentrator that was the limiting case. Hence, for the microphone testing, all of the tests were performed solely on the blue concentrator.

Figure 4 below shows each the four tests above run under two different conditions:
- the microphone attached to the concentrator with no external casing
- the microphone attached to the concentrator when surrounded by a cardboard box filled with sponge foam

The set-up and explanation of the sponge foam as noise isolation can be found in the [Hardware and Circuitry](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Hardware-and-Circuitry) page.

The y-axis on Figure 4 is measured as a percentage of the maximum reading that the microphone is capable of receiving. The size of the bars themselves represent the mean noise level over the duration of the 60 second tests.

[[https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/3.%20final_output/5_testing_results/assets/Foam_graph.png]]

**Figure 4:** Bar chart from the microphone testing performed on the blue concentrator.

It is clear from Figure 4 that without any surrounding casing to eliminate the effects of external noise, that the microphone would not provide a useful measure of whether or not the concentrator is running. However, by surrounding the sensor with foam (apart from on the side of the sensor that was in direct contact with the oxygen concentrator), the largest noise readings were then found for the case where the concentrator was running. Following this testing, it was then determined that the microphone would be incorporated into the final prototype.


# Combined Sensor Testing

Once the testing of the individual sensors had been completed, we combined the sensors to create one complete circuit as shown in [Hardware and Circuitry](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Hardware-and-Circuitry).

We then performed further testing to see how we could use the sensors to determine whether or not the concentrator was running. The three pieces information that were being calculated were:
- The 10s rolling mean of the accelerometer magnitude
- The 10s rolling standard deviation of the accelerometer magnitude
- The 10s rolling mean of the microphone reading

The accelerometer magnitude was being measured in "g" and the microphone output was being measured as a % of the maximum value it was capable of reading.

We then performed the following tests:
- Concentrator on
- Concentrator off and no noise
- Concentrator off and being rolled around
- Concentrator off and being carried around
- Concentrator off and noise from walking, talking and other random Dyson Centre workshop noise

The data from the tests that were run over a 60 second time period were plotted on a 3D scatter plot as shown in Figure 5 below.

[[https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/3.%20final_output/5_testing_results/assets/3d_plot_combined_tests.png]]

**Figure 5:** 3D scatter plot showing the datapoints from the various test scenarios.

Figure 5 itself cannot be used to interpret the data as it shows a 3d space on a 2d screen. However, it should help to understand the following discussion points from testing. In order to traverse the 3d space the [test data](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/tree/main/5.%20test_data_sets) can be found in the GitHub repository and the code to run can be found [here](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/blob/main/4.%20code/combined_sensors_code/python_code_read_from_serial/3dplot_pastdata.py)

Once all of the data was plotted in the 3d space it was possible to investigate how the different sources of noise would occupy the space. It became quickly apparent that it was possible to separate all of the noise sources from the 'on' case by setting a threshold for each of the three axes, which all had to be met at the same time to show that the concentrator was running. These thresholds have been plotted on the scatter plot as planes.

The only noise case that violated all of these thresholds at once was rolling the concentrator around on a rough floor. However, we anticipate this will cause only a slight discrepancy in use data due to the length scales of each case (the concentrator will be running for hours each day but only moved for a few minutes). This should be confirmed with further testing. Methods to investigate this effect and potentially eliminate it are discussed in the [Future Work](https://github.com/Technology-for-the-Poorest-Billion/2024-OVSI/wiki/Future-Work) page.

Excluding the effect of rolling the concentrator around, the threshold system was 100% accurate over the duration of all tests performed throughout this project. However, further testing over longer duration timescales should be performed to verify this level of accuracy.


