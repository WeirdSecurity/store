Project title: Linux System Resource and Process Monitor

Programming language: Python 3

Operating system: Ubuntu Linux, Linux Mint, Debian, or WSL2

Objective: Develop a real-time monitoring utility to display CPU utilization, RAM usage, disk utilization, and active processes.
Features
- Display CPU usage percentage.
- Display total, used, and available RAM.
- Display disk utilization.
- Show the top 10 processes consuming CPU.
- Display process ID, name, CPU usage, and memory usage.
- Refresh the monitoring dashboard automatically.
- Allow the user to terminate a selected process.
The project uses the psutil library, which provides access to system and process information.
1. Install the required library
Open the Linux terminal and execute:

python3 --version
python3 -m pip install psutil

If the system does not allow a global installation, use a virtual environment:
python3 -m venv oslab
source oslab/bin/activate
pip install psutil


2. Complete Python program
Create a file named linux_system_monitor.py.
The program below is a complete terminal-based system monitor. It refreshes every 3 seconds and includes a process termination option.
"""
Mini Project 1: Linux System Resource and Process Monitor

Features:
1. CPU monitoring
2. RAM monitoring
3. Disk monitoring
4. Top 10 CPU-consuming processes
5. Automatic dashboard refresh
6. Safe process termination with confirmation

Run:
    python3 linux_system_monitor.py

Terminate a process:
    python3 linux_system_monitor.py --kill PID
"""

import argparse
import os
import time
import psutil
from datetime import datetime


REFRESH_INTERVAL = 3
TOP_PROCESSES = 10


def clear_screen():
    """Clear the terminal screen."""
    os.system("clear")


def get_cpu_information():
    """Return CPU utilization and core information."""
    cpu_usage = psutil.cpu_percent(interval=0.5)
    logical_cores = psutil.cpu_count(logical=True)
    physical_cores = psutil.cpu_count(logical=False)

    return cpu_usage, logical_cores, physical_cores


def get_memory_information():
    """Return RAM utilization information."""
    memory = psutil.virtual_memory()

    total_gb = memory.total / (1024 ** 3)
    used_gb = memory.used / (1024 ** 3)
    available_gb = memory.available / (1024 ** 3)

    return total_gb, used_gb, available_gb, memory.percent


def get_disk_information():
    """Return disk utilization information."""
    disk = psutil.disk_usage("/")

    total_gb = disk.total / (1024 ** 3)
    used_gb = disk.used / (1024 ** 3)
    free_gb = disk.free / (1024 ** 3)

    return total_gb, used_gb, free_gb, disk.percent


def get_top_processes():
    """Return the top processes based on CPU consumption."""
    processes = []

    for process in psutil.process_iter(
        ["pid", "name", "memory_percent"]
    ):
        try:
            process.cpu_percent(interval=None)

            processes.append(process)

        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue

    # Wait briefly to calculate process CPU utilization.
    time.sleep(0.2)

    process_information = []

    for process in processes:
        try:
            cpu_usage = process.cpu_percent(interval=None)

            memory_usage = process.info.get(
                "memory_percent", 0.0
            )

            process_information.append({
                "pid": process.pid,
                "name": process.info.get("name", "Unknown"),
                "cpu": cpu_usage,
                "memory": memory_usage or 0.0
            })

        except (
            psutil.NoSuchProcess,
            psutil.AccessDenied
        ):
            continue

    process_information.sort(
        key=lambda item: item["cpu"],
        reverse=True
    )

    return process_information[:TOP_PROCESSES]


def display_dashboard():
    """Display the complete system monitoring dashboard."""

    while True:
        clear_screen()

        print("=" * 75)
        print("          LINUX SYSTEM RESOURCE AND PROCESS MONITOR")
        print("=" * 75)

        print(
            "System Time:",
            datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        )

        # CPU Information
        cpu, logical, physical = get_cpu_information()

        print("\n[1] CPU INFORMATION")
        print("-" * 75)
        print(f"CPU Utilization : {cpu:.2f}%")
        print(f"Logical Cores   : {logical}")
        print(f"Physical Cores  : {physical}")

        # Memory Information
        total, used, available, percentage = (
            get_memory_information()
        )

        print("\n[2] MEMORY INFORMATION")
        print("-" * 75)
        print(f"Total RAM       : {total:.2f} GB")
        print(f"Used RAM        : {used:.2f} GB")
        print(f"Available RAM   : {available:.2f} GB")
        print(f"RAM Utilization : {percentage:.2f}%")

        # Disk Information
        total_disk, used_disk, free_disk, disk_percent = (
            get_disk_information()
        )

        print("\n[3] DISK INFORMATION")
        print("-" * 75)
        print(f"Total Disk      : {total_disk:.2f} GB")
        print(f"Used Disk       : {used_disk:.2f} GB")
        print(f"Free Disk       : {free_disk:.2f} GB")
        print(f"Disk Utilization: {disk_percent:.2f}%")

        # Process Information
        print("\n[4] TOP 10 CPU-CONSUMING PROCESSES")
        print("-" * 75)

        print(
            f"{'PID':<10}"
            f"{'PROCESS NAME':<30}"
            f"{'CPU (%)':<15}"
            f"{'MEMORY (%)':<15}"
        )

        print("-" * 75)

        processes = get_top_processes()

        for process in processes:
            print(
                f"{process['pid']:<10}"
                f"{process['name'][:28]:<30}"
                f"{process['cpu']:<15.2f}"
                f"{process['memory']:<15.2f}"
            )

        print("\n" + "=" * 75)
        print("Dashboard refreshes automatically.")
        print("Press Ctrl+C to stop monitoring.")
        print("To terminate a process, use:")
        print("python3 linux_system_monitor.py --kill PID")
        print("=" * 75)

        time.sleep(REFRESH_INTERVAL)


def terminate_process(pid):
    """Terminate a selected process after confirmation."""

    try:
        process = psutil.Process(pid)

        print("\nSelected Process")
        print("-" * 40)
        print(f"PID  : {process.pid}")
        print(f"Name : {process.name()}")

        confirmation = input(
            "\nDo you want to terminate this process? (yes/no): "
        )

        if confirmation.lower() == "yes":
            process.terminate()

            try:
                process.wait(timeout=5)
                print("Process terminated successfully.")

            except psutil.TimeoutExpired:
                print("Process did not terminate within 5 seconds.")
                print("No forceful termination was performed.")

        else:
            print("Process termination cancelled.")

    except psutil.NoSuchProcess:
        print("Error: Process does not exist.")

    except psutil.AccessDenied:
        print("Error: Permission denied.")

    except Exception as error:
        print("Error:", error)


def main():
    """Main program."""

    parser = argparse.ArgumentParser(
        description="Linux System Resource and Process Monitor"
    )

    parser.add_argument(
        "--kill",
        type=int,
        metavar="PID",
        help="Terminate a selected process after confirmation"
    )

    args = parser.parse_args()

    if args.kill is not None:
        terminate_process(args.kill)

    else:
        try:
            display_dashboard()

        except KeyboardInterrupt:
            print("\nSystem monitoring stopped.")


if __name__ == "__main__":
main()




3. Execute the program
Open the terminal in the folder containing the Python file.
python3 linux_system_monitor.py
The dashboard will display:
===========================================================================
          LINUX SYSTEM RESOURCE AND PROCESS MONITOR
===========================================================================

System Time: 2026-11-04 10:30:00

[1] CPU INFORMATION
---------------------------------------------------------------------------
CPU Utilization : 25.40%
Logical Cores   : 8
Physical Cores  : 4

[2] MEMORY INFORMATION
---------------------------------------------------------------------------
Total RAM       : 15.50 GB
Used RAM        : 6.20 GB
Available RAM   : 9.30 GB
RAM Utilization : 40.00%

[3] DISK INFORMATION
---------------------------------------------------------------------------
Total Disk      : 250.00 GB
Used Disk       : 120.00 GB
Free Disk       : 130.00 GB
Disk Utilization: 48.00%

[4] TOP 10 CPU-CONSUMING PROCESSES
---------------------------------------------------------------------------
PID       PROCESS NAME                  CPU (%)        MEMORY (%)
---------------------------------------------------------------------------
1234      firefox                       12.50          4.20
2345      python3                       8.20           2.10
3456      code                          5.10           3.50



The displayed values are illustrative. Actual values will depend on the student's computer.
Terminate a process
First, identify the PID from the dashboard.
Then execute:
python3 linux_system_monitor.py --kill 1234


The program will ask for confirmation before terminating the selected process. Students should only terminate processes they own and should not attempt to terminate critical system processes.

