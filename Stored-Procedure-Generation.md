This is an overview how how the stored procedure generation works. Take the table below when you run the generate_crud_procedures_for_tables query on a database that has the table defined in it it will generate you stored procedures that fully match the data types and names of all the columns
    ```
sql   
    create table dbo.Note
(

	NoteId bigint not null identity (1, 1),

	ReferenceTypeId smallint not null,

	ReferenceEntityId bigint not null,

	Body nvarchar(1000) not null,

	CreatedByUserId int not null,

	CreatedDate datetime not null,

	IsRemoved bit not null,

	PRIMARY KEY(NoteId)

);```