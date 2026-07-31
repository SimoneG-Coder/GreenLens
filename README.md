# GreenLens
It is a framework that utilizes a Large Language Model (LLM) to refactor 
Java source code specifically for hardware-level energy reduction. To quantify this reduction, we propose 
the Dynamic Hardware-Aware Code Optimization (DHACO) algorithm. Unlike static energy 
estimation models, DHACO integrates real-time Windows Management Instrumentation (WMI) to extract 
dynamic host-machine hardware telemetry. By combining physical execution time with live motherboard 
voltage and frequency registers, DHACO provides a highly accurate, localized measurement of energy 
consumption in Joules. We demonstrate that AI-driven structural refactoring can drastically reduce the 
physical energy footprint of an algorithm, proving that hardware-aware optimization is critical for 
sustainable software engineering. 
