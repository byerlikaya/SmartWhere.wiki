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

    [WhereClause(PropertyName = "Name"]
    public string PublisherName { get; set; }

    [WhereClause("Book.Name")]
    public string BookName { get; set; }

    [WhereClause("Books.Author.Name")]
    public string AuthorName { get; set; }
}
```