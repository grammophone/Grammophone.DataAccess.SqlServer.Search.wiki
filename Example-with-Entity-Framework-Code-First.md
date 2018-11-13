We will proceed with an example for full-text searching through entities named `ClaimType`:

```C#
public class ClaimType
{
  public virtual int ID { get; set; }

  [MaxLength(256)]
  public virtual string Name { get; set; }

  public virtual string Description { get; set; }

  [MaxLength(256)]
  public virtual string Tags { get; set; }
}
```

We also define a complex type called `KeyRank` which serves as a specialized pair of IDs of entities found and their corresponding search relevance rank:

```C#
[ComplexType]
public class KeyRank
{
  public virtual int ID { get; set; }

  public virtual int Rank { get; set; }
}
```

After our initial migration is run, the table `ClaimTypes` is created in our SQL Server.
Then we create a full-text catalog, a full-text index on table `ClaimTypes`
and a SQL server function to search claim types via the full-text index:

```SQL
CREATE FULLTEXT CATALOG ClaimTypesCatalog;

CREATE FULLTEXT INDEX ON [ClaimTypes]
(
  [Name]
    LANGUAGE 1033,
  [Description]
    LANGUAGE 1033,
  [Tags]
    LANGUAGE 1033
)
KEY INDEX [PK_dbo.ClaimTypes]
ON ClaimTypesCatalog
WITH CHANGE_TRACKING AUTO;

GO

CREATE FUNCTION ClaimTypeSearchKeys(@expression nvarchar(4000))
RETURNS TABLE AS
RETURN
  SELECT TOP 100 PERCENT kr.[KEY] AS [ID], SUM(kr.[RANK]) AS [Rank] FROM
  (
    SELECT [KEY], [RANK] * 4 AS [RANK]
    FROM CONTAINSTABLE(
      [ClaimTypes],
      ([Name], [Tags]), 
      @expression) 
    
    UNION
    
    SELECT [KEY], [RANK] * 1 AS [RANK]
    FROM CONTAINSTABLE(
      [ClaimTypes],
      ([Description]), 
      @expression) 
  ) AS kr
  GROUP BY kr.[KEY];

GO
```

We will map the above function to a homonymous function in our DbContext descendant. We will use the [CodeFirstFunctions](https://github.com/moozzyk/CodeFirstFunctions) library for this purpose and will add the following line in our `OnModelCreating` method override of our `DbContext` descendant:

```C#
modelBuilder.Conventions.Add(new FunctionsConvention<ClaimsDbContext>("dbo"));
```

Then, in our `DbContext` descendant we define:
```C#
[DbFunction(nameof(ClaimsDbContext), nameof(ClaimTypeSearchKeys))]
public IQueryable<KeyRank> ClaimTypeSearchKeys(string queryExpression)
{
  var queryExpressionParameter = queryExpression != null ?
    new ObjectParameter("expression", queryExpression) :
    new ObjectParameter("expression", typeof(string));

  return ((IObjectContextAdapter)this).ObjectContext.CreateQuery<KeyRank>(
    $"[{nameof(ClaimsDbContext)}].[ClaimTypeSearchKeys](@expression)",
    queryExpressionParameter);
}
```

The above function is composable in other LINQ queries. We may leverage it to return more than pairs of IDs and ranks.
Thus we will map the search results to a LINQ function returning `IQueryable<RankedEntity<ClaimType>>` results, where `RankedEntity<E>` is:

```C#
public class RankedEntity<E>
{
  public E Entity { get; set; }

  public int Rank { get; set; }
}
```

The composing function will use a query `parser` from the
[Grammophone.DataAccess.SqlServer.Search](https://github.com/grammophone/Grammophone.DataAccess.SqlServer.Search/) library to convert from google-like syntax to `CONTAINS`/`CONTAINSTABLE` syntax. It will be itself
composable for further LINQ building:

```C#
public IQueryable<RankedEntity<ClaimType>> ClaimTypeRankedSearch(
  string query,
  SearchPhraseMode searchPhraseMode)
{
  (string queryExpression, _) = parser.ParseToText(query, searchPhraseMode);

  if (String.IsNullOrWhiteSpace(queryExpression))
  {
    return from ct in this.ClaimTypes
           select new RankedEntity<ClaiType> { Entity = ct, Rank = 1 };
  }

  var joinedQuery = from ct in this.ClaimTypes
                    join kr in this.ClaimTypeSearchKeys(queryExpression)
                    on ct.ID equals kr.ID
                    select new RankedEntity<ClaimType>
                    {
                      Entity = ct,
                      Rank = kr.Rank
                    };

  return joinedQuery;
}
```

In the above, `parser` is a `SearchParser` instance.