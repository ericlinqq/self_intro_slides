---
title: "**Self Introduction**"
author: "Yu-Siou (Eric) Lin"
---

About Me
---

![image:width:30%](311554046_YU_SIOU_LIN.JPG)

<!-- alignment: center -->

```c
struct Profile yu_siou = {
  .name = "Yu-Siou (Eric) Lin",
  .title = "Graduate | MIPLab | CS | NYCU"
  .skills = "C, C++, Python, Lua, Git, Linux, Neovim"
  .passions = "Problem Solving, Continuous Learning"
  .goals = "Contributing to Impactful Projects"
};
```

<!-- end_slide -->

<!-- jump_to_middle -->

Research
---

<!-- end_slide -->

Early Detection of Emergency Events in a Long-Term Care Setting via Smart Mattress Data Analytics
---

# Motivation & Objective

## Problem

Taiwan faces a **hyper-aged society**, placing a _heavy burden_ on **long-term care** staff. Traditional, **reactive patrols** often fail to detect _time-sensitive emergencies_ , missing the golden window for intervention.

## Objective

To develop a **proactive** and **non-invasive** anomaly detection system using **smart mattress** data to provide _real-time alerts_ for resident emergencies.

# Methodology

A novel _Two-Stage_ **Anomaly Detection Framework** was proposed to balance _recall_ and _precision_.
> Data -> Feature Engineering -> Stage 1 -> Stage 2 -> Alert

## Data Source

Activity time-series data from smart mattresses of 217 residents.

## Feature Engineering

54 features were engineered, combining `Time-Domain` statistics (mean, std, skewness) and `Frequency-Domain` metrics (via FFT, e.g., spectral energy, entropy) to capture comprehensive activity patterns.

<!-- end_slide -->

Early Detection of Emergency Events in a Long-Term Care Setting via Smart Mattress Data Analytics
---

# Methodology

## Stage 1 (Broad Filtering)

Unsupervised - `Isolation Forest (IF)`

- Goal: Optimize _Recall_ (Sensitivity).
- Action:
Sifts through massive data to identify all potentially anomalous data points. It assumes anomalies are "easier to isolate."
- Outcome:
`High recall`, but a **massive number** of **false positives** (false alarms).

## Stage 2 (Precise Classification)

Supervised - `LightGBM`

- Goal: Optimize _Precision_.
- Action:
Takes the `"potential anomalies"` from Stage 1 as input. Uses the 54 features + the `IF anomaly score` to _classify_ them as `"True Emergency"` or `"False Alarm"` (non-critical, unusual activity).
- Outcome:
Achieved a `Higher Precision`, while maintaining a **reasonable recall**.

<!-- end_slide -->

<!-- jump_to_middle -->

Projects
---

<!-- end_slide -->

Bare Metal OS on RPi
---

 To master fundamental OS concepts, I designed and built a monolithic kernel from scratch for the _RaspberryPi 3B+_, achieving a stable runtime environment capable of `loading and executing user-space programs`.

# Efficient & Scalable Memory Management

Engineered a complete subsystem featuring

- `Buddy System` (page allocator)
- `Slab Allocators` (for kernel objects).

# Virtual Memory

Implemented a robust VM system with

- `Demand Paging`
- `Copy-on-Write (CoW)`.

# Concurrency & Scheduling

- Implemented a comprehensive interrupt handling mechanism (IRQs) for `asynchronous I/O`.
- `Timer Multiplexing` to handle multiple timer events.
- Developed a preemptive, `priority-based scheduler with aging` that managed multiple user process and handled some `POSIX signals`.

> Skills: C, ARM Assembly, ARMv8-A, OS Kernel Development

<!-- end_slide -->

Linux Kernel Module: Fibdrv
---

The goal was to learn more about how a modularized OS works and the details of Linux Kernel Module In addition, systematically investigate _kernel performance overhead_. The key challenge was how to _measure performance accurately_ in kernel space. The driver efficiently computes up to at least the `100,000th Fibonacci number`.

# Algorithm Optimization

- Implemented a `Fast Doubling algorithm`. Achieved a at least `4x speedup` compared to standard iterative methods.

# Custom Arbitrary-Precision Big Integer Library

- Maintain multi bytes array to represent a big integer

# High-Precision Measurement

- Reduced performance measurement noise through strategic `kernel boot parameter tuning` (e.g., isolcpus, nohz_full).
- The `Armv8-A generic timer` lacked sufficient resolution for fine-grained analysis.
- Integrated the `Performance Monitoring Unit (PMU)` via `perf_events` for high-precision CPU cycle counting.

# Performance Bottleneck Diagnosis

Diagnosed and quantified a `300% latency` increase in standard method using `kmalloc` operations, identifying `cold-cache` penalties as the root cause.

> Skills: C, Linux Kernel Module Programming, ARMv8-A, perf_events

<!-- end_slide -->

Other Experience
---

Beyond my technical projects, I've cultivated strong communication, organizational, and teamwork skills through my roles as a TA and lab administrator.

# Teaching Assistant, _Algorithms_ [CSIC30072] @ NYCU

Course management, `grading homework/exams`, holding office hours, and `clarifying algorithmic concepts` for students.

# Operational Support, MIPLab @ NYCU

Managed all `lab finances`, including budget planning, vendor procurement.

# Member, Pop Dance Club @ NYCU

Performed in the annual showcase and served as a `Camp Counselor` (guiding new members).

# Volunteer, Cultural Service Team @ NYCU

Served as an `instructor` and `mentor` for elementary school students during service camps.

<!-- end_slide -->

Awards
---

# Honor Student, 1st Semester of 2022 Academic Year

![image:width:60%](Certificate_of_Excellence.jpg)

<!-- end_slide -->

<!-- jump_to_middle -->

Thank you
---
