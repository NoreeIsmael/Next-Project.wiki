# Mermaid
```mermaid
gantt
    title Next-Project

    section Planning
    Requirements Analysis     :a1, 2024-04-30, 4w
    System Design             :a2, after a1, 3w

    section Implementation
    Coding                    :b1, after a2, 4M

    section Testing
    System Testing            :c1, after b1, 14d

    section Maintenance
    Deployment                :d1, after c1, 14d
    Maintenance               :d2, after d1, 30d

```

# Use case

![Use Case drawio](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/004e5ce6-e600-459f-85d1-daed75278c49)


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
    Rating INT, -- Scale from 1-5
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

# Teknologier
- Angular 2 som Frontend
- ASP.NET WEB API som Backend.

# Kravspecifikation

## De vigtigste

- Web App (GUI)

- Visualisere data

- Tilpasseligt spørgeskema.

- Adgang for admin, Instruktør og elev.

- Opbevaring af data på en server.

## Ekstra ting

- Data historik af tidligere svar

- Versionshistorik af gamle spørgsmål.

- Meddelelser eller Notifications til Instruktører eller Elever når de har svaret.

- Text to speech