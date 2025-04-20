# 🧪 NTU Timetabling System – Test Suite

This folder contains test files to verify the correctness of the timetabling system. It includes both **unit tests** (for individual features) and **user acceptance tests** (simulating Admin and Student behavior).

---

## 📁 Contents

| File | Description |
|------|-------------|
| `test_timetable.cpp` | Unit test for adding and retrieving timetable sessions |
| `sample_admin_flow.txt` | Simulated input for Admin creating a timetable |
| `expected_output_admin.txt` | Expected output from admin test input |
| `sample_student_flow.txt` | Simulated input for Student viewing timetable |
| `expected_output_student.txt` | Expected output from student test input |
| `README.md` | This file, documenting how to run the tests |

---

## 🧪 How to Run Tests

### 🛠️ Compile with g++ or any C++17+ compatible compiler:

Make sure you compile using the source files in `SRC/` along with the test files.

```bash
g++ -std=c++17 -o test_timetable test_timetable.cpp ../SRC/TimetableManager.cpp
./test_timetable

