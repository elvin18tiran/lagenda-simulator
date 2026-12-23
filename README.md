# Lagenda 110 systems simulator

An interactive simulator of the Yamaha Lagenda 110 (T110S, kick start only, rotary shift) for learning how the bike works and practising fault-finding. Start it, ride it, break it on purpose, then find the fault with a virtual multimeter, spark tester and compression gauge.

**Open it here: https://elvin18tiran.github.io/lagenda-simulator/**

Everything is in one HTML page with nothing to install: you can also download `index.html` and open it in any modern browser.

## What's inside

- **Engine:** cutaway drawing, valve timing chart and a live dyno curve
- **Fuel and air:** carburettor circuits (pilot, needle, choke) and the mixture they make
- **Electrical:** wiring diagram with live currents and charging
- **Drive and brakes:** automatic clutch, 4-speed rotary-shift gearbox (N-1-2-3-4-N), brakes and a sprocket calculator
- **Test bench:** multimeter, spark tester and compression gauge
- **Fault lab:** 50 faults to switch on, common complaints to load, and a mystery-customer mode
- **Diagnose:** pick the symptoms and get likely causes ranked, with checks and fixes
- **Specs and service:** specifications, wire colours and the service schedule

## Strip-down trainer

A second page: a 3D model of the kick-start, rotary-shift bike (T110S) that you take apart and put back together, one bolt at a time.

**Open it here: https://elvin18tiran.github.io/lagenda-simulator/trainer/**

It has 25 guided workshop jobs, a parts index with catalogue numbers, and a quiz. Part numbers come from the parts catalogue. Torque values, wear limits and the order of work come from the service manual of a sister bike (Yamaha Sirius T110LSE), so confirm them for your own bike before you tighten anything. The 3D view uses [three.js](https://threejs.org) (MIT licence, included in the `trainer` folder).

## Sources and accuracy

Built from the Yamaha parts catalogue (T110SE/T110S, 2007) and the Yamaha owner's manual (T115S, 2013). Figures are tagged by source: owner's manual, parts catalogue, a published figure for the same Yamaha engine family, or a simulation assumption.

It is a teaching model, so treat its numbers as approximate. When it disagrees with a real bike, trust the bike and the official service manual.

This is an unofficial fan project, not made or endorsed by Yamaha Motor.
