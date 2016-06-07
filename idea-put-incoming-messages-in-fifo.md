# Introduction
Presently, the [limitations in the readme](https://github.com/ge0rg/bluetoothle-tnc#limitations) state that "The current implementation will "lose" packets if they are not READ before the next packet comes in..." One way to overcome this is to put the incoming packets in a FIFO. They will still be available to the central (phone) via characteristic `0x0002`. However, the packet returned by reading that characteristic is the packet at the head of the FIFO.

# Operation
To discard the packet at the head of the FIFO, the central decrements the FIFO length--call this characteristic `0x0003`. Instead of characteristic `0x0002` being the notify characteristic, now `0x0003` is the notify characteristic. As soon as a new packet comes in, the central knows how many packets are buffered in the TNC. It is then the job of the central to:

1. Read the packet characteristic (`0x0002`)
2. Decrement the FIFO length characteristic (`0x0003`)--The TNC then sends a notification of its new decremented value.
3. Once the central has received the notification, it is free to read the packet characteristic (`0x0002`) again.

![Sequence diagram](https://ibin.co/2jt9CVagAozy.png)

# Ramifications
The peripheral can store as many packets as its internal (or external) memory allows. The central may read them at any time. Also, if the TNC needs to do processing on each packet in the FIFO or retrieve it from slow memory, the central will know when that processing is done because it will receive a notification--it can then proceed to read the packet characteristic with the full knowledge that the packet data is intact.

# Other Options
This could be simplified by backing packet characteristic with a FIFO but without the FIFO length characteristic. In this alternate design, the TNC removes the head packet in the FIFO as soon as the central reads it. There are some disadvantages to this:

1. The central doesn't know how many packets are in the buffer
2. The central doesn't have the chance to re-read a packet. As soon as it reads the characteristic, that packet is gone.
3. At least for the NRF51 SDK, I haven't found a way to detect reads on characteristics. Perhaps other chips support this.