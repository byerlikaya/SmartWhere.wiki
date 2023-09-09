# Scenario

Let's consider a project where there are books and their authors, all belonging to a publishing house. 

Let's assume that our entities for the database tables are as follows.
```csharp
public class Publisher
{
    public int Id { get; set; }

    public string Name { get; set; }

    public IEnumerable<Book> Books { get; set; }
}
```
```csharp
public class Book
{
    public int Id { get; set; }

    public string Name { get; set; }

    public Author Author { get; set; }

}
```
```csharp
public class Author
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Surname { get; set; }
}
```
Now, let's examine how we can intelligently perform a `Where` operation when fetching data from these tables.

# Request

Let's assume the name of our object is `PublisherSearchRequest`.

1. It must be signed with `IWhereClause`.
```csharp
 public class PublisherSearchRequest : IWhereClause
```
2. The properties we want to use for conditions must be marked with the `WhereClause` attribute.
```csharp
public class PublisherSearchRequest : IWhereClause
{
    [WhereClause]
    public int Id { get; set; }

    [WhereClause(PropertyName = "Name")]
    public string PublisherName { get; set; }

    [WhereClause("Book.Name")]
    public string BookName { get; set; }

    [WhereClause("Books.Author.Name")]
    public string AuthorName { get; set; }
}
```
Of course, the fields in our entities and DTO's will have different names. Let's examine how we can define them.

# WhereClause Attribute

We mentioned that we should mark our properties with WhereClause. Let's look at the methods to specify which entity field corresponds to the WhereClause property for indicating different field names.

## Name

If the property name is the same in both the entity and the DTO;
```csharp
[WhereClause]
public int Id { get; set; }
```
If the property name is different in the entity and the DTO;

`PropertyName` should be the same as the property name in the entity

```csharp
[WhereClause(PropertyName = "Name")]
public string PublisherName { get; set; }
```
```csharp
[WhereClause("Name")]
public string PublisherName { get; set; }
```
## WhereClauseOperator 

Properties with `WhereClause` work with the 'and' operator by default in queries. We can set the `WhereClauseOperator` property for the 'or' operator
```csharp
[WhereClause(WhereClauseOperator.Or)]
public int Id{ get; set; }
```
```csharp
[WhereClause("Name", WhereClauseOperator.Or)]
public string PublisherName { get; set; }
```
```csharp
[WhereClause(PropertyName = "Name", WhereClauseOperator = WhereClauseOperator.Or)]
public string PublisherName { get; set; }
```
## Method

String properties with `WhereClause` are queried by default using the `Contains` method in queries. If desired, we can perform this using the 
`StartsWith` and `EndsWith` methods.
```csharp
[WhereClause(method: Method.StartsWith)]
public string Name { get; set; }
```
```csharp
[WhereClause("Name", Method = Method.StartsWith)]
public string PublisherName { get; set; }
```
```csharp
[WhereClause("Name", Method = Method.EndsWith)]
public string PublisherName { get; set; }
```
If the field we want to query is located in sub-tables, in this case, we have rules for defining `Name` for `WhereClause`.

# Name Rules

When we want to query for `Id` and `Name` from the `Publisher` table, we make the definitions as explained in the examples above.

```csharp
public class Publisher
{
    public int Id { get; set; }

    public string Name { get; set; }

    public IEnumerable<Book> Books { get; set; }
}

public class Book
{
    public int Id { get; set; }

    public string Name { get; set; }

    public Author Author { get; set; }

}

public class Author
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Surname { get; set; }
}
```
If we want to query based on the Name field within the Books list under Publisher;

```csharp
[WhereClause("Book.Name")]
```
Here, in the `'Book.Name'` definition, 'Book' can be the name of an Entity or a Property, for example, `'Books.Name'`.

Similarly, if we want to query based on a property in the Author object under Book;

```csharp
[WhereClause("Book.Author.Name")]
```
## Note
> For now, we can go up to 3 levels, but work is ongoing for a fully flexible structure.