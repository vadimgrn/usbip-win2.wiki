* **Persistent devices will be attached each time the driver is loaded**
  * They are marked as Auto in GUI
  * usbip.exe has following commands to manage persistent devices
    * `usbip port --stash` Mark listed devices as persistent
    * `usbip list --stashed` List persistent devices
    * `usbip attach --stashed` Attach persistent devices

* **If attach fails, the driver will attempt to attach the device in the background.**
* If attached device is disconnected (network error, etc.), the driver will also try to reattach it.
* **It will not reattach if the server returns USBIP_ERROR_ST_DEV_BUSY "Device busy (already exported)".** This restriction will be removed in the next release.
* HLKM\SYSTEM\CurrentControlSet\Services\usbip2_ude\Parameters has **values that affect reattach algorithm**
  * **ReattachFirstDelay**, default is 30 seconds. The first reattach attempt will be after this delay. The first delay after disconnection is always 30 seconds, you cannot change it.
  * Each new attempt will be after a delay that is 1.5 times longer than the previous one.
  * **ReattachMaxDelay**, default is 8*60 seconds. The delay will stop increasing if it reaches this value.
  * **ReattachMaxAttempts**, default is 20. If the number of attempts exceeds this value, the driver will stop trying. Zero disables reattachment altogether.
  * **Absolute limits** are set for these parameters in the driver
    * **Minimum delay** is one second
    * **Maximum delay** is one hour
    * **The sum of all delays** cannot exceed 72 hours. This limits the number of attach attempts.
  * The default values ​​give you the following picture
```
0, delay=30s, total=30s -> 0h, 0m, 30s
1, delay=45s, total=75s -> 0h, 1m, 15s
2, delay=67s, total=142s -> 0h, 2m, 22s
3, delay=100s, total=242s -> 0h, 4m, 2s
4, delay=150s, total=392s -> 0h, 6m, 32s
5, delay=225s, total=617s -> 0h, 10m, 17s
6, delay=337s, total=954s -> 0h, 15m, 54s
7, delay=480s, total=1434s -> 0h, 23m, 54s
8, delay=480s, total=1914s -> 0h, 31m, 54s
9, delay=480s, total=2394s -> 0h, 39m, 54s
10, delay=480s, total=2874s -> 0h, 47m, 54s
11, delay=480s, total=3354s -> 0h, 55m, 54s
12, delay=480s, total=3834s -> 1h, 3m, 54s
13, delay=480s, total=4314s -> 1h, 11m, 54s
14, delay=480s, total=4794s -> 1h, 19m, 54s
15, delay=480s, total=5274s -> 1h, 27m, 54s
16, delay=480s, total=5754s -> 1h, 35m, 54s
17, delay=480s, total=6234s -> 1h, 43m, 54s
18, delay=480s, total=6714s -> 1h, 51m, 54s
19, delay=480s, total=7194s -> 1h, 59m, 54s
```
* Use this Python script to evaluate other values
```
total = 0
max_total = 2*60*60 # two hours

delay = 30 # ReattachFirstDelay
max_delay = 8*60 # ReattachMaxDelay

for i in range(1000): # ReattachMaxAttempts
        total = total + delay
        if total > max_total:
            break
        
        hours = int(total/(60*60))

        mins = int((total - 60*60*hours)/60)
        assert mins < 60

        secs = total - 60*60*hours - 60*mins
        assert secs < 60

        print(f"{i}, delay={delay}s, total={total}s -> {hours}h, {mins}m, {secs}s")

        if delay != max_delay:
                delay = int(3*delay/2) # get_delay()
                if delay > max_delay:
                        delay = max_delay
```
* **Attach can be executed multiple times in a row for the same device.** If necessary, the connection attempts will be restarted from scratch each time. It's OK to do this even if the device is already connected, it's harmless.
* **To stop attach attempts**
  * Press "Stop" or "Stop All" buttons in GUI
  * `usbip attach --remote <host> --bus-id <id> --stop` Stop attach attempts to this device 
  * `usbip attach --stop-all` Stop all active attach attempts
* **Detach command has nothing to do with stopping attach attempts.** It requires a port number that you don't already have.
