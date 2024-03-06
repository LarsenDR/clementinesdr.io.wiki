# Background

This project is base on the concept of USB based SDR receivers.  There are a large number of USB2 SDRs available for years but because of the USB configuration, the maximum bandwidth is limited.  

This project is to build a USB based receiver using USB 3 and greater bandwidth devices.

# Overview

The philosophy of this project is to utilize high speed, large bandwidth USB I/O and perform most of the signal processing in a multi-core computer.  The other idea is to use system services to process the data stream once and then multicast slices to divide out the bits of spectrum in which the user is interested.

![](https://github.com/LarsenDR/clementinesdr.io/blob/main/clementinesdr_rev1.png)

Current development has focused on receive only hardware. The receiver is a based on the Cypress high speed USB chip and a analog to digital chip to create the one very large data stream. The other important competent of the that Hardware board is the ability to time stamp the data stream so that we can record a specific time to the IQ stream.


# Links

### Github Links

**Witten, Dave**, KD0EAG,  Kicad file for Cypress Develop board SDR (https://github.com/wittend/HF103-min)

**Venturi, Franco**, K4VZ, Gnuradio module to handle rtp stream, (https://github.com/fventuri/gr-rtp)

**Venturi, Franco**, K4VZ, Gnuradio module to handle rtp stream, (https://github.com/fventuri/gr-rtp)

**Venturi, Franco**, K4VZ, Gnuradio module to handle osmosdr stream, (https://github.com/fventuri/gr-osmosdr)

**Venturi, Franco**, K4VZ, Gnuradio module to view wide band spectrum, (https://github.com/fventuri/ka9q-web)

**McDermott, Tom**, N5EG, Code to go with McDermott video listed below, (https://github.com/Tom-McDermott/Miscellaneous)

**Karn, Phil**, KA9Q, Github for ka9q-radio code, (https://github.com/ka9q/ka9q-radio)

**Robinett, Rob**, AI6VN, Github for wsprdaemon code, (https://github.com/rrobinett/wsprdaemon)


### Website Links

**Robbinet, Rob**, AI6VN, Wspr daemon code and other WSPR resources (works with Kiwisdr and ka9q-radio), (http://wsprdaemon.org/)

**Turner, Clint**, KA7OEI, Resources for ka9q-radio,  (some pages out of date) (https://www.sdrutah.org/info/using_ka9q_radio.html)

### RFC

Networking Working Group RFC 3550 RTP: A Transport Protocol for Real-Time Applications 
(https://datatracker.ietf.org/doc/html/rfc3550)

Overview of the Internet Multicast Routing Architecture 
(https://www.rfc-editor.org/rfc/rfc5110.html)

Considerations for Internet Group Management Protocol (IGMP) and Multicast Listener Discovery (MLD) Snooping Switches 
(https://www.rfc-editor.org/rfc/rfc4541)

Internet Group Management Protocol (IGMP) / Multicast Listener Discovery (MLD)-Based Multicast Forwarding ("IGMP/MLD Proxying")
(https://www.rfc-editor.org/rfc/rfc4605)

Multicast Router Discovery
(https://www.rfc-editor.org/rfc/rfc4286)

### Videos links

#### ka9q-radio

**Karn, Phil**, KA9Q (karn@ka9q.net) 2018. Realtime Multicast for SDR Module Interconnection [PDF Paper](References/dcc2018.pdf) -- [PDF Slides](https://files.tapr.org/meetings/DCC_2018/DCC2018-KA9Q-Multicast4SDR-Interconnect.pdf). 37th ARRL and TAPR Digital Communications Conference, Albuquerque, New Mexico. [Video](https://youtu.be/D1LYLDGknOY)

**Karn, Phil**, KA9Q (karn@ka9q.net) 2021. The KA9Q-Radio Package  [PDF](https://files.tapr.org/tech_docs/DCCpapers/DCC2021s%20pages%2041%20-%2053.pdf). 40th ARRL and TAPR Digital Communications Conference, [Video](https://www.youtube.com/watch?v=VrMoNnctrqo&t=13s)

**Karn, Phil**, KA9Q (karn@ka9q.net) 2022.  SDR Forum Dayton Hamvention. 

**Karn, Phil**, KA9Q (karn@ka9q.net) 2023.  PAPA Club Meeting Presentation 2023 [Video](https://youtu.be/7nhBFSGby2o)

#### Tom N5EG

**McDermott, Tom**, N5EG, Getting started with ka9q-radio part 1, [Video](https://www.youtube.com/watch?v=3UPhhbkz0Tw)

**McDermott, Tom**, N5EG, Episode 2 Getting started with ka9q-radio - Monitoring WWV and CHU audio using the terminal, examining signal details with gnuradio, and saving IQ signal using DigitalRF (HDF5 format). [Video](https://www.youtube.com/watch?v=iPVvCNn0mBE&t=1288s)

**McDermott, Tom**, N5EG, Episode 3 Getting started with ka9q-radio -  WSPR, FT4, and FT8 decoders using KA9Q-Radio. [Video](https://www.youtube.com/watch?v=E76865qcZUo)

**McDermott, Tom**, N5EG, Episode 4 Getting Started with ka9q radio - Wideband Spectral display, [Video](https://www.youtube.com/watch?v=K5ml2SuGNSs)
