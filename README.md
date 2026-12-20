# Netig - The tool for analysing network topologies

![Version](https://img.shields.io/badge/version-prerelease-blue)<br>
Netig will serve as a network topology analyser and attack automation platform for red-team missions.
It is currently in **planning**. Meaning that the main code and design is still being written.

## MVP (minimal viable product)

The mvp will only include wifi listening capabilities and provide a basic user interface to see the network topology

### Features

- Listening to wifi with WPA2.
- Recording and presenting fundemental entities in the design:
  1. **Endpoint computers**: regular computers using the internet (internet clients)
  2. **Routers**: manage routing information between networks
  3. **Connection**: between 2 devices (routers/endpoint computers) on the internet
- ciphen all artificats collected in recording to a central orchastrator who will in turn be in charge of keeping data on the above entities
- make an application that consumes this data and presents it in a nice ui. may have minimal configuration powers
- Availablity only in Linux.
