# Database diagram

```mermaid
erDiagram

User {
  uuid id
  string email
  string fullName
  enum role
}

Course {
  uuid id
  int year
  enum semester
  User[] teachers
  User[] students
}

Team {
  uuid id
  uuid courseId
  int number
}

Assignment {
  uuid id
  uuid courseId
  string name
  date dueDate
  boolean published
  boolean individual
}

AssignmentField {
  uuid id
  uuid assignmentId
  string name
  enum type
}

Delivery {
  uuid id
  uuid assignmentId
  uuid studentOrTeamId
}

DeliveryField {
  uuid id
  uuid deliveryId
  uuid assignmentFieldId
  object value
}

Analyzer {
  uuid id
  uuid assignmentId
  string name
  file script
}

Analysis {
  uuid id
  uuid analyzerId
  datetime startedAt
  datetime completedAt
}

AnalysisField {
  uuid id
  uuid analysisId
  uuid deliveryId
  string name
  enum dataType
  object value
}

User }o--o{ Course : "teacher"
User }o--o{ Course : "student"
User }o--o{ Team: ""
Team }o--|| Course : ""

Assignment }o--|| Course : ""
AssignmentField }o--|| Assignment : ""

Delivery }o--|| Assignment : ""
Delivery ||--o{ User : "If individual"
Delivery ||--o{ Team : "If teams"

DeliveryField }o--|| Delivery : ""
DeliveryField }o--|| AssignmentField : ""

Analyzer }o--|| Assignment : ""
Analysis }o--|| Analyzer : ""

AnalysisField }o--|| Analysis : ""
AnalysisField }o--|| Delivery: ""

```
