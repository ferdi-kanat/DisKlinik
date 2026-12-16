# DisKlinik

Windows Forms desktop application for a dental clinic. The interface is in Turkish. From the main menu (`Anasayfa`) the user opens screens for patients, appointments, treatments, and prescriptions.

![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Database](https://img.shields.io/badge/database-LocalDB-orange)

`Program.cs` starts `MainMenu`. Each data screen can open the other screens, return to the main menu, or exit. Navigation creates a new form and hides the current one. Exit asks for confirmation before closing the application.

## What the screens do

| Screen | Form | What it stores |
| --- | --- | --- |
| Hasta | `PatientForm` | Patient name, phone, address, birth date, gender (`Kadin` or `Erkek`), and allergy notes |
| Randevu | `AppointmentForm` | Patient, treatment, date, and a fixed time slot (`09.00-10.00`, `10.30-11.30`, `12.00-13.00`, `13.30-14.30`) |
| Tedavi | `TreatmentForm` | Treatment name, cost, and description |
| Receteler | `PrescriptionForm` | Patient, treatment, cost, medication, and quantity. The grid can be sent to a print preview |

Patients, appointments, and treatments can be saved, updated, and deleted. Prescriptions can be saved and deleted. Delete asks for confirmation.

Each data screen filters its grid as the search box changes:

- Patients: name, phone, address
- Appointments: patient name, treatment name
- Treatments: treatment name, cost, description
- Prescriptions: patient name, treatment name, medication

Appointment and prescription patient lists are filled from `HastaTbl`. Appointment treatments are filled from `TedaviTbl`. On the prescription screen, choosing a patient fills the treatment field from the first `RandevuTbl` row returned for that patient. The treatment cost is then read from `TedaviTbl`. If that patient has no appointment row, the treatment and cost fields are cleared.

Validation runs before writes:

- Patients require name, phone, address, birth date, and gender. Phone length must be 10–15 characters. Allergy may be empty.
- New appointments require a patient, a treatment, and a time, and the date cannot be before today. The past-date check applies only when creating an appointment.
- Treatments require a name, a description, and a cost that parses as a number greater than zero.
- Prescriptions require a patient, a treatment, and a cost greater than zero. If a quantity is entered, it must be an integer greater than zero. Medication may be empty.

Failed checks and database errors are shown in a message box.

## Technology

| Piece | Used here |
| --- | --- |
| Language | C# |
| UI | Windows Forms on .NET Framework 4.7.2 |
| UI library | [Guna.UI2.WinForms](https://www.nuget.org/packages/Guna.UI2.WinForms) 2.0.4.7 (`packages.config`) |
| Data access | ADO.NET (`System.Data.SqlClient` from the framework) |
| Database | SQL Server Express LocalDB, instance `(LocalDB)\MSSQLLocalDB` |
| Solution | Classic (non-SDK) project, `DisKlinik.sln`, Visual Studio 2022 solution file, MSBuild tools version 15.0 |

Guna.UI2.WinForms is the only NuGet package. SQL access comes from the .NET Framework `System.Data` reference.

## Project layout

```
DisKlinik/
├── Program.cs                      Application entry point
├── MainMenu.cs                     Main menu
├── PatientForm.cs                  Patients
├── AppointmentForm.cs              Appointments
├── TreatmentForm.cs                Treatments
├── PrescriptionForm.cs             Prescriptions
├── Business/                       Validation and save/update/delete
│   ├── PatientManager.cs
│   ├── AppointmentManager.cs
│   ├── TreatmentManager.cs
│   └── PrescriptionManager.cs
├── Repositories/                   SQL for each table
│   ├── PatientRepository.cs
│   ├── AppointmentRepository.cs
│   ├── TreatmentRepository.cs
│   └── PrescriptionRepository.cs
├── DataAccess.cs                   Opens the connection and runs commands
├── ConnectionString.cs.example     Template for the local connection string
├── DataGridViewHelper.cs           Grid id lookup and SqlParameter helper
├── NavigationHelper.cs             Form navigation and exit confirmation
├── DisKlinik.sln
├── DisKlinik.csproj
└── packages.config
```

Save, update, and delete go through the manager classes in `Business/`. Those classes validate input and call the repositories. Loading a grid, searching, and filling combo boxes call the repository classes directly from the form.

SQL text lives in the repository classes and uses parameters built with `DataGridViewHelper.CreateParameter`.

## Database

The app attaches a LocalDB file named in `ConnectionString.cs`. Queries expect these tables and columns. Patient and treatment names are stored as text on appointments and prescriptions; the queries do not declare foreign keys.

| Table | Columns read and written by the app |
| --- | --- |
| `HastaTbl` | `HId`, `PatientName`, `Phone`, `Address`, `BirthDate`, `Gender`, `Allergy` |
| `TedaviTbl` | `TId`, `TreatmentName`, `Cost`, `Description` |
| `RandevuTbl` | `RId`, `PatientName`, `TreatmentName`, `AppointmentDate`, `AppointmentTime` |
| `ReceteTbl` | `RecId`, `PatientName`, `TreatmentName`, `TreatmentCost`, `Medication`, `MedicationQuantity` |

Column types are not defined in this repository. Create a LocalDB `.mdf` that contains these tables before running the app. This repository does not include the database file or a `CREATE TABLE` script.

`ConnectionString.cs` is gitignored. The project file compiles that filename, so the build needs the file present.

## Build and run

This is a Windows desktop app.

1. Install Visual Studio 2017 or later with the .NET desktop development workload and the .NET Framework 4.7.2 targeting pack. The checked-in solution file is from Visual Studio 2022. SQL Server Express LocalDB (`MSSQLLocalDB`) is included with that workload.
2. Clone the repository and open `DisKlinik.sln`.
3. Create the local connection file and point it at your database file:

   ```bat
   copy ConnectionString.cs.example ConnectionString.cs
   ```

   `ConnectionString.cs.example` uses this shape. Replace the path with the `.mdf` you created:

   ```csharp
   ConnectionString = @"Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=C:\PATH\TO\YOUR\DentalDb.mdf;Integrated Security=True;Connect Timeout=30"
   ```

4. Restore the Guna.UI2.WinForms package. Visual Studio does this from `packages.config`, or from a Developer Command Prompt:

   ```bat
   nuget restore DisKlinik.sln
   ```

5. Build and run with F5, or:

   ```bat
   msbuild DisKlinik.sln /p:Configuration=Debug
   bin\Debug\DisKlinik.exe
   ```

   Release output is `bin\Release\DisKlinik.exe`.

## License

MIT License. See [LICENSE](LICENSE).

Ferdi Kanat — initial work. Repository: [https://github.com/ferdi-kanat/DisKlinik](https://github.com/ferdi-kanat/DisKlinik)
