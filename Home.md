# Student Affairs Exam Scheduler — Wiki

## Package Structure
- `ess`: Application entry point (`Main`)
- `ess.domain`: `Course`, `Student`, `Classroom`, `Dataset`, `ExamSession`, `Slot`, `PeriodSettings`, `Diagnostic`
- `ess.io`: `DatasetImporter`, `ImportProblem`, `ImportResult`, `ScheduleStore`
- `ess.se`: `SchedulingEngine`
- `ess.ui`: `MainWindow`, `PeriodDialog`, `HelpWindow` (with `help.html` under `src/main/resources`)

## Input Files (UTF-8)
- **Classrooms:** One classroom per line in `Classroom_ID;Capacity` format with a positive integer capacity.
- **Attendance Lists:** A course code line followed by a student ID list in square brackets (for example, `['Std_ID_001', 'Std_ID_002']`).
- **Optional ID Lists:** Course list and student list files (such as `sampleData_AllCourses.csv` and `sampleData_AllStudents.csv`) used for reference checks.

## Offline Setup and Execution
1. Build the executable JAR with `mvn clean package` to produce `target/ExamScheduler-1.0.0.jar`.
2. On a target machine with only JRE 17+ installed, place the JAR and `run-exam-scheduler.bat` in the same folder.
3. Start the application using `run-exam-scheduler.bat` or `java -jar ExamScheduler-1.0.0.jar`.

## Acceptance Checks
- **10 days × 4 slots:** Sample dataset produces `COMPLETE` with 0 unscheduled courses.
- **5 days × 4 slots:** Sample dataset produces `INFEASIBLE` and lists the unscheduled courses.
- **Corrupted/invalid `.ess` files:** Rejected without opening, preserving the current workspace state.


## Windows installer (v1.0.0)
1. Download Setup.exe from https://github.com/Onorde/SE302-Project-ESS/releases/tag/v1.0.0 on Windows x64.
2. Run Setup.exe and follow the prompts. The package includes a runtime and sample data.
3. Start the application; use Help > User Manual or F1 for guidance.

The checks above are expected outcomes. Clean-PC and offline acceptance have not been performed at this time.