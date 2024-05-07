Welcome to the Next-Project wiki!

# Use case
![image1](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/c34b292c-cf21-4c57-ab4b-580b10a71a92)

# SQL og ER Diagram
## ER Diagram
![Er Diagram](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/641597ce-d86e-4fd8-868b-15a38bfcc3b7)

## SQL
```SQL
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Email NVARCHAR(100),
    Password NVARCHAR(50)
);

CREATE TABLE Teachers (
    TeacherID INT PRIMARY KEY,
    Email NVARCHAR(100),
    Password NVARCHAR(50)
);

CREATE TABLE Admin (
    AdminID INT PRIMARY KEY,
    Email NVARCHAR(100),
    Password NVARCHAR(50)
);

CREATE TABLE Questions (
    QuestionID INT PRIMARY KEY,
    QuestionText NVARCHAR(MAX)
);

CREATE TABLE QuestionLists (
    ListID INT PRIMARY KEY,
    ListName NVARCHAR(100)
);

-- many-to-many
CREATE TABLE QuestionListMapping (
    ListID INT,
    QuestionID INT,
    PRIMARY KEY (ListID, QuestionID),
    FOREIGN KEY (ListID) REFERENCES QuestionLists(ListID),
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID)
);
CREATE TABLE Answers (
    AnswerID INT PRIMARY KEY,
    QuestionID INT,
    AnswerText NVARCHAR(MAX),
    Rating INT, -- You can adjust the data type according to your rating scale
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID)
);

CREATE TABLE StudentAnswers (
    StudentAnswerID INT PRIMARY KEY,
    StudentID INT,
    QuestionID INT,
    AnswerID INT,
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID),
    FOREIGN KEY (AnswerID) REFERENCES Answers(AnswerID)
);
CREATE TABLE TeacherAnswers (
    TeacherAnswerID INT PRIMARY KEY,
    TeacherID INT,
    QuestionID INT,
    AnswerID INT,
    FOREIGN KEY (TeacherID) REFERENCES Teachers(TeacherID),
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID),
    FOREIGN KEY (AnswerID) REFERENCES Answers(AnswerID)
);
```

# Mockups
![Mockup V2 drawio](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/6317425d-e6f4-4445-99ba-96608b78e465)

![image2](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/dfcd248e-67a2-4319-b191-033523db8f73)
