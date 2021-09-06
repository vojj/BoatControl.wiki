I wanted to test the application with PyCharm, especially the UI. I don't know is an elegant way, but ist working great for me.

Try to load the pigpio library. Like this:
```
try:
    import pigpio  # start pigpio on pi first!!
except Exception:  # Fallback for non pi env
    from classes.class_gpio_mock import Gpio_mock as pigpio
```
Create a new class gpio_mock to load this class instead of pigpio. That's it.
```
class Gpio_mock(object):
    def __init__(self,  pin=13, direction=0):  # BCM GPIO13
        self.pin = pin
        self.value = False
```
With this class, you can do what you can imagine. But, first, add a UI to simulate your inputs and outputs. May I will do this later.