# System-Cortex

A runtime framework managing resource scheduling, decision tracking, state persistence, and system operation for hardware interaction.

System-Cortex is a modular and robust framework designed to manage the complex orchestration required for hardware interactions. It acts as a runtime layer, ensuring predictable resource scheduling, meticulous decision tracking, reliable state persistence, and seamless system operation, crucial for managing complex hardware or software environments.

## ✨ Features

*   **Runtime Resource Management:** Implements sophisticated resource scheduling and synchronization mechanisms (`register_lock`, `cpu`, `filesystem`).
*   **Advanced Decision Tracking:** Provides a subsystem for tracking state transitions and strategic decisions (`decision_tracker`, `reachability_subsystem`).
*   **State Persistence:** Mechanisms for enduring state tracking and history management (`edge_store`, `repo_state`, migration tracking).
*   **Hardware Emulation & Interaction:** Core capabilities for simulating or managing physical computations and interactions (`emulation`, `cpu`).
*   **Metrics & Monitoring:** Built-in service for tracking performance metrics across the system (`metrics_service`, `benchmark`).
*   **Modular API:** Exposed API for plug-in functionality and interaction handling (`tool_registry`, `plugin_loader`, `function_registry`, `daemon_handler`).
*   **Robust Error Handling:** Comprehensive systems for managing and reporting runtime errors (`error`, `sdk_error`).
*   **System Utility:** Tools and utilities for command parsing, physical task conversion, and data parsing (`xargs_parser`, `physical_task_converter`, various custom utilities).

## 🧠 Architecture Overview

The System-Cortex architecture centers around a core runtime engine that interacts heavily with state stores, hardware models, and external plugin APIs.

*   **Core Engine (`core/`):** Manages essential system logic including state tracking (`repo_state`, `decision_tracker`), system metrics, register locking, hardware emulation, and basic configuration.
*   **Database Layer (`db/`):** Handles persistent state storage (`edge_store`, transaction records) and facilitates history tracking for system states.
*   **API Layer (`api/`):** Provides hooks for external systems, allowing for loadable plugins, function calls, and daemon management.
*   **Utilities (`utils/`):** Contains helper functionality for parsing configuration (YAML/TOML), processing data (`xargs_parser`), handling physical tasks, and abstracting system concerns.
*   **Migration:** Dedicated modules for managing historical data and adapting states across system upgrades (`epoch_data`, `bitemporal_row`).

## 🚀 Setup

### Prerequisites

To compile and run the System-Cortex framework, ensure you have the following installed:
*   Rust (stable)
*   Cargo

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/gopherlover156/System-Cortex.git
    cd System-Cortex
    ```

2.  Build the project using Cargo:
    ```bash
    cargo build --release
    ```

3.  Run the executable (commands and specific execution steps depend on environment setup, referencing associated YAML definitions like `cef_build.yml` and `github_actions.yaml`).

## 📜 Dependencies

This project is written in Rust and relies on standard Cargo dependencies for general system operation and utility functions. (Specific dependencies are defined in `Cargo.toml`).

## 🤝 Contributing

Contributions are welcome. Please feel free to open issues or submit pull requests to enhance System-Cortex.