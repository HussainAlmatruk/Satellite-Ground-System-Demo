# Satellite-Ground-System-Demo
# CubeSat "Ops-in-a-Box" - A Simulated Ground Segment
A simulated satellite ground segment using Open MCT, COSMOS, and GMAT.

**Project Status:** In Development 

## Objective
A personal project to simulate a satellite ground segment using open-source tools. This project is designed to build and demonstrate skills in telemetry visualization, command sequencing, and mission planning relevant to spacecraft operations.

## Technology Stack
* **Visualization:** NASA Open MCT
* **Mission Planning:** NASA GMAT
* **Command & Control:** OpenC3 COSMOS

---

## Core Features

* **Mission Planning:** Use NASA's GMAT to calculate satellite orbits and ground pass times.
* **Command & Telemetry Server:** Use OpenC3 COSMOS to handle simulated data streams and commands.
* **Data Visualization:** Use NASA's Open MCT for a real-time mission control dashboard.
* **Satellite Simulation:** A custom Python script will act as the "satellite," generating realistic telemetry based on the GMAT flight plan and sending it to the COSMOS server.

---

## Technology Stack

| Component             | Technology                                      |
| --------------------- | ----------------------------------------------- |
| **Mission Planning** | NASA General Mission Analysis Tool (GMAT)       |
| **Dashboard** | NASA Open MCT                                   |
| **Server & C2** | OpenC3 COSMOS (run via Docker)                  |
| **Simulation Script** | Python                                          |

---

## Getting Started

To run this project, you will need Docker Desktop installed and running.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/OpenC3/cosmos-project.git](https://github.com/OpenC3/cosmos-project.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd cosmos-project
    ```
3.  **Launch the server with Docker:**
    ```bash
    docker-compose up
    ```
4.  **Access the dashboard** by navigating to `http://localhost:2900` in your web browser.
