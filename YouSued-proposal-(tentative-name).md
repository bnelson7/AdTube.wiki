Welcome to the full_stack_project wiki!

**users**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  username | string  |  not null, indexed, unique |   |   |
|  email | string  | not null, indexed, unique  |   |   |
| password_digest  |  string | not null  |   |   |
| session_token  | string  | not null, indexed, unique  |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |

**comments**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  body | string  | not null  |   |   |
| user_id  | string  | not null, indexed, foreign_key  |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |
| upvotes  | integer |   |   |   |
| downvotes  | integer |   |   |   |

**likes/dislikes**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  comment_id | string  | not null, indexed, foreign_key  |   |   |
|  video_id | string  | not null, indexed, foreign_key  |   |   |
| user_id  | string  | not null, indexed, foreign_key  |   |   |
| status  | string  |   |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |

**Uploads**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  comment_id | string  | not null, indexed, foreign_key  |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |

**Views**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  view_count | integer  |  |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |

**Subscribers**
| col name  | data type  | details  |   |   |
|---|---|---|---|---|
|  id | integer  | not null, primary key  |   |   |
|  subscriber_count | integer  |  |   |   |
|  created_at | datetime  | not null  |   |   |
| updated_at  | datetime  |  not null |   |   |


