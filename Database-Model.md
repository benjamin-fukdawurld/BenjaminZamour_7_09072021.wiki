# Database Model

## The application's logic

### The Department entity

A department must contain an id and a name.
A department may contain several employees.

An employee may provide the id of the department he belongs to. 
An employee may belong to 0 (when the value is not attributed) or 1 department. 

### The Employee entity

A employee must have a employee name, an email and a password and to simplify logic an id.

A employee may also provide additional information such as:
* first name
* last name
* job title
* birthdate
* biography
* department

An employee also has a priviledge level. The priviledge default value is zero and only administrators can affect priviledge value

An employee may publish several post but every post belong to only one employee.

An employee may comment several post, each comment belong to only one employee and one post.

An employee may respond to one comment with another comment, the response follow the same constraints as any comment.

## The Post entity

A post must contain an id, an employee id (the author id) a title and a publication date.

A post may also contain additional information such as:
* a media url (if an image or a video is provided
* a list of tags
* a description
* the last modification date (if the post has been modified)

## The comment entity

A comment must contain an id, an employee id (the author id), a post id, a publication date, a text
A comment may also provide additional information such as:
* a comment id (the id of the comment it responds to, if any)
* the last modification date (if the comment has been modified)

## The vote entity

A vote msut contain an employee id (the author id), either a post id or a comment id and a vote value (the semantic of the value depends on the application)

A vote belong to only one employee and either only one post or only one comment.
If an employee has already voted for a comment or a post he can change the value of his vote or remove it but he cannot vote more than once for the same content.


## The database schema
![schema de la base de données](https://github.com/benjamin-fukdawurld/BenjaminZamour_7_09072021/blob/design-database/docs/database_model.png?raw=true)

This schema is non agnostic to avoid dependance with any database system.

The project uses a relational database system (PostgreSQL) so the field will use SQL data types but the schema does take this in consideration