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

![image](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/2f9d2cf0-27c2-4970-9325-d9e2bdddebd0)


# SQL og ER Diagram
## ER Diagram
![Untitled](https://github.com/Alex-School0-0x/Next-Project/assets/24715174/1b761494-8086-480d-b7a5-24db74a4ffa0)


## SQL
```SQL
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Email NVARCHAR(100) NOT NULL,
    Password NVARCHAR(255) NOT NULL,
    Name NVARCHAR(100),
    DateCreated DATETIME DEFAULT GETDATE(),
    LastLogin DATETIME
);

CREATE TABLE Teachers (
    TeacherID INT PRIMARY KEY,
    Email NVARCHAR(100) NOT NULL,
    Password NVARCHAR(255) NOT NULL,
    Name NVARCHAR(100),
    DateCreated DATETIME DEFAULT GETDATE(),
    LastLogin DATETIME
);

CREATE TABLE Admin (
    AdminID INT PRIMARY KEY,
    Email NVARCHAR(100) NOT NULL,
    Password NVARCHAR(255) NOT NULL,
    Name NVARCHAR(100),
    DateCreated DATETIME DEFAULT GETDATE(),
    LastLogin DATETIME
);

CREATE TABLE Questions (
    QuestionID INT PRIMARY KEY,
    QuestionText NVARCHAR(MAX) NOT NULL
);

CREATE TABLE QuestionLists (
    ListID INT PRIMARY KEY,
    ListName NVARCHAR(100) NOT NULL
);

CREATE TABLE QuestionListMapping (
    ListID INT,
    QuestionID INT,
    PRIMARY KEY (ListID, QuestionID),
    FOREIGN KEY (ListID) REFERENCES QuestionLists(ListID),
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID)
);

CREATE TABLE RatingLabels (
    LabelID INT PRIMARY KEY,
    QuestionID INT,
    Rating INT CHECK (Rating BETWEEN 1 AND 5),
    LabelText NVARCHAR(MAX) NOT NULL,
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID),
    UNIQUE (QuestionID, Rating)
);

CREATE TABLE Answers (
    AnswerID INT PRIMARY KEY,
    QuestionID INT,
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID)
);

CREATE TABLE StudentAnswers (
    StudentAnswerID INT PRIMARY KEY,
    StudentID INT,
    QuestionID INT,
    AnswerID INT,
    Rating INT CHECK (Rating BETWEEN 1 AND 5),
    AnswerDate DATETIME DEFAULT GETDATE(),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (QuestionID) REFERENCES Questions(QuestionID),
    FOREIGN KEY (AnswerID) REFERENCES Answers(AnswerID)
);

CREATE TABLE TeacherAnswers (
    TeacherAnswerID INT PRIMARY KEY,
    TeacherID INT,
    QuestionID INT,
    AnswerID INT,
    Rating INT CHECK (Rating BETWEEN 1 AND 5),
    AnswerDate DATETIME DEFAULT GETDATE(),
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