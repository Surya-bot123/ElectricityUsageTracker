# Electricity Usage Tracker

A Java console-based application for managing residential electricity meter readings, calculating monthly and total unit consumption over a 3-month cycle, and persisting resident records to a local text file.

---

## Features

- **Operator Profile Display**: Displays the active operator's ID and name on application startup.
- **Resident Registration**: Register a resident with a unique Resident ID, name, unique meter number, opening meter reading, and readings for Months 1, 2, and 3.
- **Reading & Duplicate Validation**:
  - Ensures the opening reading is non-negative (`>= 0`) and each subsequent monthly reading is greater than or equal to the previous reading.
  - Prevents duplicate Resident IDs and duplicate Meter Numbers (case-insensitive check).
- **Individual Resident Report**: Look up a resident by ID to view their meter readings, calculated units consumed per month, and total units consumed.
- **View All Residents**: Displays a summary list (`ID | Name | Meter Number`) of all registered residents.
- **View All Reports**: Prints detailed consumption reports for every registered resident.
- **Delete Resident**: Lists registered residents, prompts for a Resident ID and a `yes/no` confirmation, and removes the record if confirmed.
- **Automatic File Persistence**: Automatically loads saved records from `residents.txt` on startup and saves changes whenever a resident is registered or deleted.

---

## Technologies & Concepts Used

### Language & Tooling
- **Java** (configured for **JavaSE-21** in Eclipse `.classpath`)
- **Eclipse IDE** (`.project`, `.classpath`, `.settings/`)

### Java Standard Library & Design
- **Object-Oriented Programming (OOP)**:
  - **Abstraction & Inheritance**: `User` (`abstract class`) defines common user properties (`id`, `name`) and an abstract `showProfile()` method, which `Operator` extends and overrides.
  - **Encapsulation**: `Resident` encapsulates meter readings and exposes getters along with unit calculation methods (`getMonth1Units()`, `getMonth2Units()`, `getMonth3Units()`, `getTotalUnits()`) and `displayReport()`.
- **Layered Package Architecture**:
  - `com.electricitytracker.main` — Console UI loop, menu navigation, and input validation (`Main.java`).
  - `com.electricitytracker.model` — Domain entities (`User.java`, `Operator.java`, `Resident.java`).
  - `com.electricitytracker.service` — Business logic, reporting, and file I/O (`UsageService.java`, `ReportService.java`, `FileManager.java`).
- **Collections**: `java.util.ArrayList` to manage resident records in memory.
- **File I/O**: `java.io.BufferedReader`, `BufferedWriter`, `FileReader`, `FileWriter`, and `File` using try-with-resources for safe reading and writing of `residents.txt`.
- **Console Input**: `java.util.Scanner` for interactive menu-driven CLI input.

---

## Project Structure

```text
ElectricityUsageTracker/
├── .settings/                          # Eclipse JDT & resource preferences
├── bin/                                # Compiled .class files
├── src/
│   └── com/electricitytracker/
│       ├── main/
│       │   └── Main.java               # Entry point & interactive CLI menu
│       ├── model/
│       │   ├── User.java               # Abstract base user class
│       │   ├── Operator.java           # Operator profile (extends User)
│       │   └── Resident.java           # Resident entity & unit calculations
│       └── service/
│           ├── UsageService.java       # Core CRUD & validation logic
│           ├── ReportService.java      # Single & bulk report formatting
│           └── FileManager.java        # CSV-style persistence to residents.txt
├── .classpath                          # Eclipse JavaSE-21 classpath config
├── .project                            # Eclipse project descriptor
├── Dockerfile.txt                      # Reference multi-stage Docker template
├── LICENSE                             # MIT License
└── residents.txt                       # Local flat-file data store
```

---

## How to Run

### Prerequisites
- **Java Development Kit (JDK) 21** (or compatible JDK) installed and available on your `PATH`.

### Option 1: Compile & Run from Terminal

1. Clone the repository:
   ```bash
   git clone https://github.com/Surya-bot123/ElectricityUsageTracker.git
   cd ElectricityUsageTracker
   ```

2. Compile the source files into `bin/`:
   ```bash
   javac -d bin src/com/electricitytracker/model/*.java src/com/electricitytracker/service/*.java src/com/electricitytracker/main/Main.java
   ```

3. Run the application:
   ```bash
   java -cp bin com.electricitytracker.main.Main
   ```

### Option 2: Run in Eclipse IDE
1. Open Eclipse and select **File > Import > Existing Projects into Workspace**.
2. Browse to the cloned `ElectricityUsageTracker` folder and finish the import.
3. Open `src/com/electricitytracker/main/Main.java` and click **Run** (`Ctrl+F11`).

> **Note:** `Dockerfile.txt` is included in the repository as a reference multi-stage Maven/Temurin 17 Docker template; the project currently compiles directly with Eclipse/JDK (`javac`) without a `pom.xml`.

---

## How It Works (Usage Walkthrough)

When you launch the application, it loads existing records from `residents.txt`, displays the operator profile, and presents the main menu:

```text
===== ELECTRICITY TRACKER =====
Operator ID   : 1321
Operator Name : Naveen	

===== ELECTRICITY USAGE TRACKER =====
1. Register Resident (3 Months Readings)
2. View Resident Report
3. View All Residents
4. View All Reports
5. Delete Resident
6. Exit
Enter your choice:
```

### 1. Registering a Resident
Select `1` and enter:
- **Resident ID** (integer, must be unique)
- **Resident Name**
- **Meter Number** (string, must be unique)
- **Opening Reading**, **Month 1 Reading**, **Month 2 Reading**, **Month 3 Reading** (decimals; must satisfy `0 <= opening <= month1 <= month2 <= month3`)

### 2. Viewing a Resident Report
Select `2` and enter the **Resident ID**. The application computes:
- `Month 1 Units = month1Reading - openingReading`
- `Month 2 Units = month2Reading - month1Reading`
- `Month 3 Units = month3Reading - month2Reading`
- `Total Units = Month 1 Units + Month 2 Units + Month 3 Units`

Example output:
```text
========== RESIDENT REPORT ==========
Resident ID       : 101
Resident Name     : John Doe
Meter Number      : MTR-1001
----------------------------------
Opening Reading   : 100.0
Month 1 Reading   : 220.0
Month 2 Reading   : 350.0
Month 3 Reading   : 490.0
----------------------------------
Month 1 Units     : 120.0
Month 2 Units     : 130.0
Month 3 Units     : 140.0
----------------------------------
Total Units       : 390.0
==================================
```

### 3. Data Persistence (`residents.txt`)
Records are stored in `residents.txt` in the working directory as comma-separated values (one resident per line):

```text
residentId,name,meterNumber,openingReading,month1Reading,month2Reading,month3Reading
```

Invalid or malformed lines in `residents.txt` are skipped with a console warning during startup.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
