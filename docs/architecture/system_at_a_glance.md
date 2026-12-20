# System At a Glance

This document outlines the general design of the system naming the reponsibilities for each major component involved.

## Diagram

The flow of the data is approximately as seen below, whereas the flow of config is the other way around:

```
        Capture Devices
              │ Raw frames
              ▼
          Collectors
              │ Reduced Packets
              ▼
        Main Worker ◄──── Stores/Reads state ────► Database
  ┌──────────┬┴─────────────┐
  ▼          ▼               ▼
 API        IPC         File Interface
  │          │               │
  │ Adapters ▼ For Each Type │
  └────▶User Interface◀────┘
```

## Capturing Devices & Collectors

The base data comes from physical (or virtual) capturing devices that give raw packets to the collectors. The collectors then filter out the packets and the unnecessary information and send it to the main Worker.<br>
The Collectors are the "controllers" here and are suppiled by netig. They will typically come in the form of modules in the main worker which fork off threads but may come in completely different processes, depending on config and type of device.<br>
The collectors recieve config from the main worker about packet-level filters and attempt to propogate as much of it into the physical devices/kernel and the rest do in software.

## Main Worker & Database

The main worker is responsible for configuring and setting up collectors, aggregating data and exposing the appropriate interfaces for getting data, listening to changes and updating config. <br>
The main worker keeps data about the connections in a database (maybe in memory, maybe on-file) such that it can update them easily and potentially expose them. <br>
The config may come from all communications interface as well as static config files read on launch.

## Communications Interfaces

The main worker is expected to expose several posssible interfaces to communicate with it. It will include IPC mechanism, an api that may be exposed to the internet and a file interface. <br>
Each intrerface may be allow to set up config and may restrict users using them in various ways. Nevertheless, there will be a common basis communicatio to all of them unless performance becomes an issue.

## User Interface

The user interface will show the data available and allow the user to configure data collection. <br>
It will have several adapters as to each communication interface with the default being the same basic one all of them are built over (likely IPC). <br>
Additionaly, the ui will allow to add extensions that may act on the data automatically, add new widgets, ontrol data etc.
