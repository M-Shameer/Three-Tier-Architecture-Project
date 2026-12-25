# Three-Tier Architecture Project (C# Windows Forms)

A C# Windows Forms lab project that shows the classic **three-tier architecture**: the form
never talks to the database directly. It goes through a Business Access Layer (BAL), which
calls a Data Access Layer (DAL), which runs SQL on SQL Server LocalDB.

**Stack:** C# · .NET Framework 4.7.2 · Windows Forms · ADO.NET · SQL Server LocalDB (`EmployeeDB`)

## Architecture

```mermaid
flowchart TB
    subgraph P["Presentation layer: 3layers-lab (Windows Forms)"]
        F[Form1<br/>Search box, View button, DataGridView]
    end
    subgraph B["Business layer: BAL"]
        BL[EmployeeBLL<br/>search, viewEmployee]
    end
    subgraph D["Data access layer: DAL"]
        DL[EmployeeDAL<br/>SearchEmp, viewEmp]
        DC[DBcon<br/>connection + Search query]
    end
    subgraph M["Shared model: people"]
        E[Employee<br/>empID, empName, empCell, empAddress]
    end
    DB[(SQL Server LocalDB<br/>EmployeeDB.Employee)]

    F --> BL --> DL --> DC --> DB
    F -.uses.-> E
    BL -.uses.-> E
    DL -.uses.-> E
```

Each layer is its own project in the solution, and each layer only calls the one below it.

## Class diagram

```mermaid
classDiagram
    class Form1 {
        -EmployeeBLL employee
        +Form1_Load()
        +Search_Click()
        +View_Click()
    }
    class EmployeeBLL {
        -EmployeeDAL employeeDAL
        +search(Employee e) DataTable
        +viewEmployee() DataTable
    }
    class EmployeeDAL {
        -DBcon db
        +SearchEmp(Employee e) DataTable
        +viewEmp() DataTable
    }
    class DBcon {
        +connectionString string
        +Search(string query) DataTable
    }
    class Employee {
        +empID string
        +empName string
        +empCell string
        +empAddress string
    }
    Form1 --> EmployeeBLL
    EmployeeBLL --> EmployeeDAL
    EmployeeDAL --> DBcon
    Form1 ..> Employee
    EmployeeBLL ..> Employee
    EmployeeDAL ..> Employee
```

## Search flow (sequence)

```mermaid
sequenceDiagram
    actor U as User
    participant F as Form1
    participant B as EmployeeBLL
    participant D as EmployeeDAL
    participant C as DBcon
    participant S as SQL Server

    U->>F: types an ID, clicks Search
    F->>B: search(employee)
    B->>D: SearchEmp(employee)
    D->>C: Search(query)
    C->>S: SELECT * FROM Employee WHERE id = ...
    S-->>C: rows
    C-->>D: DataTable
    D-->>B: DataTable
    B-->>F: DataTable
    F-->>U: results in the DataGridView
```

## Project structure

```
Three-Tier-Architecture-Project/
├── 3layers-lab/   # Presentation: Windows Forms (Form1)
├── BAL/           # Business Access Layer: EmployeeBLL
├── DAL/           # Data Access Layer: EmployeeDAL, DBcon
├── people/        # Shared model: Employee
└── 3layers-lab.slnx
```

## How to run

1. Open `3layers-lab.slnx` in Visual Studio.
2. Create the `EmployeeDB` database in SQL Server LocalDB with an `Employee` table
   (`id`, name, cell, address).
3. Set `3layers-lab` as the startup project and run.

## Next improvement

`EmployeeDAL.SearchEmp` builds its SQL by joining text. The next step is a parameterized query
(`SqlCommand` with `@id`) so user input can never change the SQL.

## Author

**Muhammad Shameer** · [GitHub](https://github.com/M-Shameer) · [LinkedIn](https://www.linkedin.com/in/muhammad-shameer-dev)
