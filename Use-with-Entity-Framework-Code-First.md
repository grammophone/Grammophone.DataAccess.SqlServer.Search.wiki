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

After our initial migration is run, the table `ClaimTypes` is created in our SQL Server. Then we create a the required full-text catalog and a SQL server function:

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

Then we will map the search results to LINQ function returning `IQueryable<RankedEntity<ClaimType>>` results, where `RankedEntity<E>` is:

```C#
public class RankedEntity<E>
{
	public E Entity { get; set; }

	public int Rank { get; set; }
}
```


