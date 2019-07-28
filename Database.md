# Database

## admins

|   Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| name       | varchar(255)     | utf8_unicode_ci | NO   | UNI  | NULL    |                | select,insert,update,references |         |
| email      | varchar(255)     | utf8_unicode_ci | NO   | UNI  | NULL    |                | select,insert,update,references |         |
| password   | varchar(255)     | utf8_unicode_ci | NO   |      | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |

## posts
|    Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :---------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id          | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| admin_id    | int(10) unsigned | NULL            | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| category_id | int(10) unsigned | NULL            | YES  | MUL  | NULL    |                | select,insert,update,references |         |
| title       | varchar(255)     | utf8_unicode_ci | YES  |      | NULL    |                | select,insert,update,references |         |
| body        | text             | utf8_unicode_ci | YES  |      | NULL    |                | select,insert,update,references |         |
| md_body     | text             | utf8_unicode_ci | YES  |      | NULL    |                | select,insert,update,references |         |
| html_body   | text             | utf8_unicode_ci | YES  |      | NULL    |                | select,insert,update,references |         |
| created_at  | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at  | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |

## draft_posts
|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| post       | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## published_posts
|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| post       | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## archived_posts
|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| post       | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## comments

|   Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| post_id    | int(10) unsigned | NULL            | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| body       | text             | utf8_unicode_ci | NO   |      | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |

## pending_approval_comments

|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| comment_id | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## approved_comments

|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| comment_id | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## archived_comments

|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| comment_id | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## categories

|   Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| name       | varchar(255)     | utf8_unicode_ci | NO   | UNI  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |

## tags

|   Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| name       | varchar(255)     | utf8_unicode_ci | NO   | UNI  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |

## tag_post

|   Field    |       Type       | Collation | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL      | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| tag_id     | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| post_id    | int(10) unsigned | NULL      | NO   | MUL  | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL      | YES  |      | NULL    |                | select,insert,update,references |         |

## configs

|   Field    |       Type       |    Collation    | Null | Key  | Default |     Extra      |           Privileges            | Comment |
| :--------- | :--------------- | :-------------- | :--- | :--- | :------ | :------------- | :------------------------------ | :------ |
| id         | int(10) unsigned | NULL            | NO   | PRI  | NULL    | auto_increment | select,insert,update,references |         |
| key        | varchar(255)     | utf8_unicode_ci | NO   |      | NULL    |                | select,insert,update,references |         |
| name       | varchar(255)     | utf8_unicode_ci | NO   |      | NULL    |                | select,insert,update,references |         |
| value      | text             | utf8_unicode_ci | NO   |      | NULL    |                | select,insert,update,references |         |
| created_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |
| updated_at | datetime         | NULL            | YES  |      | NULL    |                | select,insert,update,references |         |