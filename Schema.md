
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
| user_id  | integer  | not null, indexed, foreign_key  |
|  created_at | datetime  | not null  |
| updated_at  | datetime  |  not null |
| upvotes  | integer |   |
| downvotes  | integer |   |

# **likes**
| col name  | data type  | details  |
|---|---|---|
| id | integer  | not null, primary key  |
|  liker_id  | integer  | not null, indexed, foreign_key  |
| likeable  | references  | not null, indexed, foreign_key, polymorphic  |
| status  | boolean  | not null  |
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
|  upload_id | integer  | not null  |
|  created_at | datetime  | not null  |
|  updated_at | datetime  |  not null |

# **channel**
| col name  | data type  | details  |
|---|---|---|
|  id | integer  | not null, primary key  |
|  subscriber_count | integer  |  |
|  created_at | datetime  |  not null |
|  updated_at | datetime  |  not null |


