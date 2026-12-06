# IS 1476 Project - Al-Manara Student Registration System

Quality engagement for the Al-Manara University Student Registration System
(Software Quality and Experience, Imam Mohammad Ibn Saud Islamic University).

## Team
| Member | Student ID | Components |
|---|---|---|
| Rahaf Sultan Alotaibi | 445003255 | M1 (D1, D2), D8, D6 (shared) |
| Fayha Alharbi | 445005790 | M3 (D4, D5), D7, D6 (shared) |
| Ghaida Alsaif | 445004881 | M2 (D3), D9, D6 (shared) |

## Repository layout
| Folder | Content |
|---|---|
| `src/` | The application as delivered (not modified) |
| `tests/` | JUnit 5 suite (D4): R1CreditLoadTest ... R7DuplicateTest, NonFunctionalTest, TestFixtures |
| `data/` | Delivered data files (students, term, courses) |
| `docs/` | Written deliverables (D1-D9) |
| `results/` | Test run output (e.g. M3-results.txt) |

> Move the files into these folders as they are, or adjust this table to match your real structure.

## How to run the tests
Requirements: Java JDK 21, JUnit 5 console launcher 1.11.4, Windows.

Run the whole suite with one command:

    1-run-tests.bat

The run writes its output to `M3-results.txt`.
Expected result of the last run: 56 tests, 42 successful, 14 failed
(the 53 team cases plus 3 starter tests supplied with the system).

## Working rules
- Every member commits her own work under her own name and email.
- Commit messages say what was done, for example `D3: add R4 timetable test cases`.
- Do not rewrite or backdate history; the commit log is evidence for D8.
