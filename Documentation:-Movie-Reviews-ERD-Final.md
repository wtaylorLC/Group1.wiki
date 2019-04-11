# Documentation:  ERD (Entity Relationship Diagram)
Entity relationship diagram is a graphical representation of a system, it shows how system’s different parts like tables, objects, event and data interact with each other. ERD provides an initial idea for system development. It is an important part of the UML diagram. 
ERD contain relationship between different parts of the system the relationship could be:
One-to-One, One-to-Many and Many-to-Many:
•	One-to-One happens when one instance of an entity can be associated with one other entity.
•	One-to-Many happens when one instance of an entity can be associated with one or more entities.
•	Many-to-Many happens when many instances of different entities can be associated with many instances at once (although it is only possible in theory and not on paper).

![Movie Review ERD FINAL V2](https://user-images.githubusercontent.com/47627771/55959165-26433580-5c62-11e9-98d5-166a2914fc42.JPG)








 
## ERD Table Definition

Comment (CommentID, AuthorId,CommentBody,CreatedOn,CommentParentId,PostId)

User UserID,DisplayName,Email,EmailConfirmed,PasswordHash,SecurityStamp,PhoneNumberConfirmed,
TwoFaactorEnabled,LockoutEndDateUtc,LockoutEnabled,AccessFailedCount,UserName,AvatarUri)

UserRole (UserID,RoleID)

Movie (MovieID,Title,Description,Year,Length,Image,Rating)

FilmCrewMember (FilmCrewMemberID,Name,Bio,DOB,ImageUri,Role)

Role (RoleID,Name)

Genre (GenreID,Title)

