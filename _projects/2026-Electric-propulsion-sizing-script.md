---
layout: project
title: Electric Propulsion Sizing Script
description: Propulsion section of the Cornell Design Build Fly aircraft design optimizer
technologies:
  - Python
featured: True   # change to true to always show this project on your home page
image: /assets/images/M1_propulsion_airframe_envelope.jpg
imagealt: Graph of Thrust vs. Airspeed and Drag vs. Airspeed, with labels for criuse velocity.
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

As part of my work as Propulsion Subteam Lead for Cornell Design Build Fly, I rebuilt the propulsion section of our aircraft sizing and scoring script in Python. My main goal was to develop a continuous propulsion model that would give the optimizer more freedom in selecting propeller geometries rather than limiting it to a predetermined set of propellers. One of the biggest challenges throughout development was finding a balance between computational speed and accuracy. Since the sizing script evaluates thousands of potential aircraft configurations, I spent a considerable amount of time researching and benchmarking interpolation methods, restructuring how data was stored and accessed, and implementing vectorization and caching to reduce computation time. I am continuing to improve the accuracy of the continuous model, particularly in regions where propeller data is limited, while using commercial simulation software and physical thrust stand testing to evaluate its performance.

The propulsion section starts by pulling the relevant parameters from the aircraft design vector, including propeller diameter and pitch, motor KV, maximum motor power, battery configuration, and throttle. The script references a database of over 60,000 performance data points across 113 propellers, containing thrust and torque values at various airspeeds and RPMs. By interpolating between these data points, the script can estimate the performance of propeller geometries that do not explicitly exist in the database. At a given airspeed, a binary search determines the maximum achievable thrust by finding the highest feasible operating RPM while accounting for motor characteristics, battery voltage sag, throttle, current draw, and power limitations. This process is repeated across a range of airspeeds to generate thrust and flight time curves, which are passed into the rest of the sizing script to evaluate mission performance and competition score. This allows propulsion system selection to be optimized alongside the rest of the aircraft rather than treated as an independent design decision.


