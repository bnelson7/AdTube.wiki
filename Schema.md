
# **users**
| col name  | data type  | details  |
|---|---|---|
|  id | integer  | not null, primary key  |
|  username | string  |  not null, indexed, unique |
|  email | string  | not null, indexed, unique  |
| password_digest  |  string | not null  |
| session_token  | string  | not null, indexed, unique  |
|  created_at | datetime  | not null  |
| updated_at  | datetime  |  not null |

# **comments**
| col name  | data type  | details  |
|---|---|---|
|  id | integer  | not null, primary key  |
|  body | string  | not null  |
| author_id  | integer  | not null, indexed, foreign_key  |
| video_id  | integer  | not null, indexed, foreign_key  |
|  created_at | datetime  | not null  |
| updated_at  | datetime  |  not null |
| likes  | integer | not null  |

# **likes**
| col name  | data type  | details  |
|---|---|---|
| id | integer  | not null, primary key  |
|  liker_id  | integer  | not null, indexed, foreign_key  |
| likeable  | references  | not null, indexed, foreign_key, polymorphic  |
| status  | integer  | not null  |
|  created_at | datetime  | not null  |
| updated_at  | datetime  |  not null |

# **videos**
| col name  | data type  | details  |
|---|---|---|
|  id | integer  | not null, primary key  |
|  user_id | integer  | not null, indexed, foreign_key  |
|  title | string  | not null  |
|  description | string  |  |
|  views | integer  | not null  |
|  likes | integer  | not null  |
|  upload_id | integer  | not null  |
|  created_at | datetime  | not null  |
|  updated_at | datetime  |  not null |

# **channel**
| col name  | data type  | details  |
|---|---|---|
|  id | integer  | not null, primary key  |
|  owner_id | integer  | not null, foregign key  |
|  uploads | integer  | not null |
|  subscribers | integer  | not null |
|  created_at | datetime  |  not null |
|  updated_at | datetime  |  not null |


