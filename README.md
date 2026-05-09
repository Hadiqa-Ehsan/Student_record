## 2. Student_record (html)

```markdown
# 📚 Student Record Management System

A web-based student record management system built with HTML, CSS, and JavaScript. Add, view, edit, and delete student records easily.

## ✨ Features

- **Add Student** – Register new students with name, ID, grade, and subject marks
- **View Records** – Display all students in a sortable table
- **Edit Records** – Update student information
- **Delete Records** – Remove students from the system
- **Search Students** – Find students by name or ID
- **Filter by Grade** – Sort students by performance level
- **Calculate Averages** – Automatically compute student averages
- **Pass/Fail Status** – Display student standing
- **Export Data** – Save records as CSV file
- **Local Storage** – Data persists across browser sessions

## 🛠️ Technologies Used

- **HTML5** – Structure and form elements
- **CSS3** – Styling, tables, and responsive layout
- **JavaScript** – CRUD operations, search, filter, and storage
- **LocalStorage API** – Client-side data persistence

## 📁 Project Structure

```
Student_record/
├── index.html      # Main management interface
├── style.css       # Styling and responsive design
├── script.js       # CRUD logic and data handling
└── README.md       # Documentation
```

## 🔧 How to Run

1. Download or clone the project
2. Navigate to the project folder
3. Open `index.html` in your web browser

Or simply double-click the `index.html` file.

## 📖 Student Record Fields

| Field | Description |
|-------|-------------|
| Student ID | Unique identification number |
| Full Name | Student's complete name |
| Class/Grade | Year or grade level |
| Section | Class section (A, B, C) |
| Subject Marks | Marks for Math, Science, English |
| Total | Automatically calculated |
| Percentage | Automatically calculated |
| Status | Pass/Fail based on percentage |

## 📋 Sample Interface

```
====================================
    STUDENT RECORD SYSTEM
====================================

[ADD STUDENT FORM]
------------------------------------
Student ID: [________]
Full Name:  [________]
Class:      [________]
Section:    [○ A  ○ B  ○ C]

Math:     [___]
Science:  [___]
English:  [___]

[ADD RECORD] [RESET]
====================================

STUDENT RECORDS
====================================
ID  | Name     | Class | Math | Sci | Eng | Total | %   | Status
----|----------|-------|------|-----|-----|-------|-----|-------
101 | Ali Raza | 10-A  | 85   | 78  | 92  | 255   | 85% | Pass ✅
102 | Sara Khan| 10-A  | 45   | 50  | 48  | 143   | 48% | Fail ❌

[Search: ______] [Export CSV]

Actions: [Edit] [Delete]
====================================
```

## 🎯 Features in Detail

| Feature | Description |
|---------|-------------|
| Add Record | Form validation before adding |
| Edit Record | Pre-fills form with existing data |
| Delete Record | Confirmation dialog before deletion |
| Search | Real-time filtering by name or ID |
| Export CSV | Download all records as CSV file |
| Local Storage | Auto-saves data in browser |

## 📊 Grade Scale

| Percentage | Grade | Status |
|------------|-------|--------|
| 90% and above | A+ | Pass |
| 80% - 89% | A | Pass |
| 70% - 79% | B | Pass |
| 60% - 69% | C | Pass |
| 50% - 59% | D | Pass |
| Below 50% | F | Fail |

## 📌 Future Improvements

- Add photo upload for each student
- Generate report cards as PDF
- Chart visualization of class performance
- Parent/guardian contact information
- Attendance tracking module
- Fee record management
- Teacher login and role-based access
- Cloud database integration (Firebase)

## 👩‍💻 Author

**Hadiqa Ehsan**  
[GitHub Profile](https://github.com/Hadiqa-Ehsan)

## 📄 License

MIT License

---

⭐ Star this repo if you find this student management system useful!
