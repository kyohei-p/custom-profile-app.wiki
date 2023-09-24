```mermaid
erDiagram

users||--o{ skills: ""
categories||--o{ skills:""
users||--o{ works: ""
works||--o{ languages: ""

users {
  integer user_id PK
  string name
  string email
  string password
  string self_introduction
  blob avatar_image
  datetime created_at
  datetime updated_at
}

categories {
  integer category_id PK
  string name
}

skills {
  integer skill_id PK
  string name
  integer skill_level
  datetime created_at
  datetime updated_at
  integer user_id FK
  integer category_id FK
}

works {
  integer work_id PK
  string title
  string description
  blob work_thumbnail
  datetime created_at
  datetime updated_at
  integer user_id FK
　　　　string language_id FK
}

languages {
  integer language_id PK
  string name
  integer work_id FK
}
```