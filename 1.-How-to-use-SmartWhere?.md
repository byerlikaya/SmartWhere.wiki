1. Install `SmartWhere` NuGet package from [here](https://www.nuget.org/packages/SmartWhere/).

````
PM> Install-Package SmartWhere
````
2. You need to define our Request object for **SmartWhere** and sign it with the `IWhereClause` interface.
   
```csharp
 public class PublisherSearchRequest : IWhereClause
```

3. We mark the properties to be included in the filter with the `WhereClause` Attribute.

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
4. And we filter smartly. That's it.

```csharp
 [HttpPost]
 public IActionResult GetPublisher(PublisherSearchRequest request)
 {
     var result = _context.Set<Publisher>()
         .Include(x => x.Books)
         .ThenInclude(x => x.Author)
         .Where(request)
         .ToList();

     return Ok(result);
 }
```