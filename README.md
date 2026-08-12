# Student Database App (Java + SQLite + JDBC)

## 📌 Problem Statement
A console-based Java application using JDBC that allows managing student information in a SQLite database.

---

## ⚙️ Setup Instructions

### 1. Prerequisites
- Install **Java JDK 8+**
- Install **IntelliJ IDEA**
- Download **SQLite JDBC driver** from:
  https://github.com/xerial/sqlite-jdbc/releases

### 2. Add SQLite JDBC Driver
- In IntelliJ: `File > Project Structure > Libraries > + > Java`
- Select the downloaded `sqlite-jdbc-(version).jar`
- Apply and save.

### 3. Run the Program
- Open `Main.java`
- Run the file inside IntelliJ
- A `students.db` file will be created automatically in the project directory.

---

## 📚 Features
- Add new students
- View all students
- Update existing students
- Delete students
- Stores data in `students.db` (SQLite database file)

---

## 📝 Assumptions
- Student has attributes: **id (auto), name, age, course**
- Database is local (`students.db`) and created automatically
- Console-based input/output only
