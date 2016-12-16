This page contains the documentation for all relevant portions of the code for this project. This includes the `rle` package which contains the Pipistrello LX45 abstraction (in a file called `pipistrello.py`)

## Board

The `Board` class is the main abstraction of the Pipistrello board (although it can be easily adapted to other FPGA boards such as the KC705).

#### `__init__(self, experiment)`

The initialization of the board coordinates the setup of a few properties:

1. Saves the experiment (which is the `Experiment` object that is using this board) into a variable called `self.experiment`
2. Configures the devices and attributes of the experiment by attaching PMT, TTL, and LED devices (DDS devices not yet included). The names for each device can be modified within the `device_db.pyon` file within the samples directory.
3. Saves all TTL, PMT, and LED devices into arrays for ease of use within the rest of the abstraction. The devices can therefore be referenced by arrays `self.ttls`, `self.pmt`, `self.leds`.
4. Sets the latency of the board instruction time in `self.LATENCY`, which is later overridden by the latency finding subroutine.

#### `reset(self)`

Resets the core of the FPGA device. This should be called whenever an experiment is restarted, or when `RTIOUnderflow` errors may occur.

#### `find_latency(self, max_value, tries, timeout, ttl)`

Finds the minimal execution time between instructions allowed on this FPGA device. This is found by attempting to place events into the ARTIQ timeline with an amount of time between them determined by a binary search algorithm.

* `max_value` - A value to start the binary search at as the max window size (so the initial range will be [0, `max_value`]
* `tries` - The number of trials to run for each chosen latency. The timeline will attempt to pulse `ttl` for `tries` pulses. If any of these tries fails, or results in an `RTIOCollision` error, then this latency is determined to be too small for the device
* `timeout` - The total number of iterations to run the binary search algorithm for (i.e. how many different values of latency to run the trials on)
* `ttl` - The index to reference in `self.ttls` for a free TTL output on the board, with which this procedure will use to place events into the timeline

#### `led_test(self)`

Flashes the LED lights on the board as a simple test to ensure that there is a connection to the board.

#### `pulse(self, ttl, period, length)`

Pulses a given TTL channel with an indicated period for a specific length.

* `ttl` - The index of the TTL in `self.ttls` to create this pulse on
* `period` - The period (in seconds) to pulse on the `ttl`
* `length` - The number of iterations of length `period` to pulse on

#### `register_rising(self, detector, handler, start, threshold=0)`

Fires a method `handler` when the count of rising edges on a given input `detector` reaches a certain `threshold` (which defaults to 0). Returns this board for chaining capabilities. This also takes in a `start` time (in machine units) to determine when to begin a pulse sequence. Currently, this method runs forever, but will be modified soon to take in an end time as well.

* `detector` - The index of the input channel in `self.pmt` to listen on
* `handler` - A method which gets fired once `threshold` is reached
* `start` - A start time in machine units which indicates when to start listening on the `detector` channel
* `threshold` - A number of rising edges to count before firing `handler`

#### `get_echo(self, detector, handler, start, end)`

Fires a method `handler` which takes in a list of timestamps corresponding to rising and falling edges in the timeline from `start` time to `end` time. Returns this board for chaining capabilities. The list of timestamps assumes that the first value corresponds to a rising edge.

* `detector` - The index of the input channel in `self.pmt` to listen on
* `handler` - A method which gets fired once the `end` time is reached. Must accepts a list of timestamps.
* `start` - A start time in machine units which indicates when to start listening on the `detector` channel
* `start` - An end time in machine units which indicates when to stop listening on the `detector` channel

## Experiments

Within the `samples/repository/` directory, you will find a few experiments which you may find helpful as references for creating your own experiments. I have listed a few below:

1. `LedPulseTest` - This experiment with `pulse-test.py` simply flashes the LEDs on the Pipistrello board, testing the functionality of the board's `led_test()` method.
2. `TTLTest` - This experiment within `ttl-test.py` tests the default functionality of ARTIQ pulsing, creating a square wave with a period of 4 microseconds on a TTL channel given as an input parameter.
3. `PipistrelloTest` - This experiment within `pipistrelle-test.py` tests some of the core functionality of the Pipistrello board abstraction, including the `led_test()` and `rising_edge()` methods. Use this experiment to learn how to chain together multiple pulses using the abstraction.