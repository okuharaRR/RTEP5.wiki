**1. Assessment of the responsiveness of the application in the context of the task / environment.**

**2. Overall latency permitted between physical event and output (control output or display of data).**

**3. What deadlines need to be met?**

**4. What is the sampling rate?**

Only the temperature sensor does sampling with 0.2 Hz (every 2 seconds)

**5. Buffering of data: how many samples?**

**6. How does the buffering impact on the realtime performance and how much latency is introduced?**

**7. Post-processing of data and how that introduces latencies / processor load?**

There is no post-processing of data.

**8. How many channels?**

None.

**9. What bus protocol should be used (I2C, SPI, ...) and why?**

1-Wire for DS18B20 temperature sensor

**10. Low level implementation: kernel or userspace and why?**

Using userspace for the project is because the implementation of C++ would be easier for all team members to understand the code.

**11. Data flow from hardware to GUI to output with data formats, latency, processing and conversions.**

**12. How many threads are needed and/or how can the load be distributed to allow a responsive application?**

One thread is needed to dispense tea leaves to utilise the waiting time for water to be boiled in main thread.

**13. How to implement the GUI? Permitted refresh rate and latency resulted from it.**

Due to the lack of latency, it was deemed that no refresh rate is needed.

**14. Structure of the software in classes, associated unit tests to turn it into reliable software**

This is described in the [Software Wiki page](https://okuhararr.github.io/RTEP5/).

**15. Team structure: which roles in a team of 3 and how equal contributions are guaranteed?**

**16. How much time is allocated to hard, software and debugging and how is this interleaved?**

**17. Which version control software is used? How are releases / milestones done and numbered?**

**18. What is the release strategy / publication / publicity? How is that measured and deemed to be successful?**

**19. Would users of social media or generally users would like it and share it?**

**20. Measurement of success of the application in the context of the problem given and evaluation of it.**

**21. Originality of the project, impact, usefulness and able to demonstrate realtime performance.**