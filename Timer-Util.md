Tetris includes a very helpful class that allows you to create a timer with a specified time, where you can then choose to have it run a function when the timer has finished, or run code on every tick.

An example of creating a timer:
```c#
TimerUtil.Instance.CreateTimer(5000f, MyFunc, "My Timer");
```

The first parameter is the how long the timer should run for in milliseconds, then the second parameter takes a function that you want to run when the timer has finished. And finally, a name parameter, which is completley optional. If a timer is given a name, it will make sure that no other timers currently exist with that name. This can become useful in cases where a timer may accidentally be created multiple times.

If you want to run code every tick within a timer, you will need to assign a name to it. We'll make use of the timer created above.

To set the Tick event, you can do the following:
```c#
TimerUtil.Instance.GetTimer("My Timer").Tick += FuncTick;
```

And now ```FuncTick``` will be called every tick.
