---
title: "Basilisk and Vizard"
description: "Anubhav Gupta's spacecraft attitude control simulations in Basilisk, visualized in Vizard: ground-station and nadir pointing, reaction wheels, and thrusters."
intro: "Spacecraft guidance, navigation and control simulations built in Basilisk, an astrodynamics simulation framework, and visualized in Vizard."
links:
  - { label: "Official Basilisk documentation", url: "https://hanspeterschaub.info/basilisk/index.html" }

# Each video is a Google Drive file shared as "Anyone with the link".
# `drive` is the ID in its link: drive.google.com/file/d/<ID>/view
demos:
  - id: attitude-control
    title: "Spacecraft Attitude Control"
    summary: |
      A spacecraft in low Earth orbit (LEO), simulated in Basilisk and visualized in Vizard. Its attitude is controlled using modified Rodrigues parameters (MRPs).
    videos:
      - title: "Ground-station pointing"
        caption: "Solar panels pointing towards a ground station, with Zallaq Station shown."
        drive: "1TfT3pohH6SdvVx8iBjTPF3LdPEEc08Sr"
      - title: "Nadir pointing"
        caption: "Detumbling with reaction wheels, then attitude control to point one face at nadir."
        drive: "1f0hS1EivKGbswiHg-RrqbVHEYfRUjZdH"

  - id: actuators
    title: "Attitude Control with Actuators"
    summary: |
      Attitude control of a spacecraft in LEO using reaction wheels, and using thrusters with an intermittent firing scheme.
    videos:
      - title: "Reaction wheels"
        caption: "Reaction wheels in a pyramid configuration controlling the spacecraft's angular rates."
        drive: "1-X7eNYV_zeb7uXIfetNk9AOr72Z2JaOT"
      - title: "Thrusters"
        caption: "Eight thrusters firing intermittently to control the spacecraft's attitude and angular rate."
        drive: "13uT0dl5vcGc-vkJbCO0aBiE9FmIseOrH"

  - id: astrobatics
    title: "Astrobatics"
    summary: |
      Thrusters firing to spin up a spacecraft in LEO, with colorful plumes.
    videos:
      - title: "Thruster spiral"
        drive: "1ntbkmoUA_eKmu_mt2cjLxXesoK4Uh0TE"
---
