| session | |
|:---:|:---:|
| id | integer primary key autoindent |
| name | text not null |

| dairy | |
|:---:|:---:|
| id | integer primary key autoindent |
| session_id | integer references session(id) not null |
| content | text not null |
