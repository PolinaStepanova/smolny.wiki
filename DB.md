# 1. Courses
## id
## name of course (char)
## level (int)
## description (varchar)
## time (time)
## program (char)
## credit (int)
## number of students (int)


# 2. Lecturers
## id
## users_id (auto_increment)
## courses (char)

# 3. Courses_lecturers 
## id
## lecturer_id (int)
## courses_id (int)

# 4. Users
## id
## first name (char)
## middle name (char)
## last name (char)
## e-mail
## login (char)
## password (varchar)

# 5. Students
## id
## users_id (int)
## year of studying  (int)
## mon 9.10-10.40 (tinyint)
## mon 11.00-12.30(tinyint)
## mon 13.00-14.30(tinyint)
## mon 14.50-16.20(tinyint)
## mon 16.40-18.10(tinyint)
## mon 18.30-20.00(tinyint)
...
## tue: (char)
## 9.10-10.40 (time)
## 11.00-12.30(time)
## 13.00-14.30(time)
## 14.50-16.20(time)
## 16.40-18.10(time)
## 18.30-20.00(time)
## wed: (char)
## 9.10-10.40(time)
## 11.00-12.30(time)
## 13.00-14.30(time)
## 14.50-16.20(time)
## 16.40-18.10(time)
## 18.30-20.00(time)
## thu: (char)
## 9.10-10.40(time)
## 11.00-12.30(time)
## 13.00-14.30(time)
## 14.50-16.20(time)
## 16.40-18.10(time)
## 18.30-20.00(time)
## fri: (char)
## 9.10-10.40(time)
## 11.00-12.30(time)
## 13.00-14.30(time)
## 14.50-16.20(time)
## 16.40-18.10(time)
## 18.30-20.00(time)
## sat: (char)
## 9.10-10.40(time)
## 11.00-12.30(time)
## 13.00-14.30(time)
## 14.50-16.20(time)
## 16.40-18.10(time)
## 18.30-20.00(time)

# 6. Students_courses
## id
## studen_id (int)
## course_id (int)