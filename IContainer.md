# [API](https://github.com/hack2root/build/wiki/API) 

## IContainer

Link: [https://github.com/hack2root/build/blob/master/Build/IContainer.cs](https://github.com/hack2root/build/blob/master/Build/IContainer.cs)

### Properties

#### IEnumerable<string> RuntimeAliasedTypes { get; }

Returns list of registered types with type aliases. Will return list of types if constructor for each type has type alias. Type alias is text labeled dependency attribute.

```
[
    Build.Tests.TestSet3.SqlDataRepository()
]
```

#### IEnumerable<string> RuntimeNonAliasedTypes { get; }

Returns list of registered non-aliased types. Will return list of types if constructor for each type doesn't have type alias. Type alias is text labeled dependency attribute.

```
[
    System.Int32(),
    Build.Tests.TestSet3.SqlDataRepository(System.Int32),
    Build.Tests.TestSet3.ServiceDataRepository(Build.Tests.TestSet3.IPersonRepository)
]
```

#### IEnumerable<string> RuntimeTypeAliases { get; }

Returns list of registered type aliases. Will return list of type aliases if constructor for each type has type alias. Type alias is text labeled dependency attribute.

```
[
    Ho ho ho()
]
```

#### IEnumerable<string> RuntimeTypes { get; }

Returns list of registered types. Will return list of types, aliased and non-aliased

```
[
    Build.Tests.TestSet3.SqlDataRepository(),
    System.Int32(),
    Build.Tests.TestSet3.SqlDataRepository(System.Int32),
    Build.Tests.TestSet3.ServiceDataRepository(Build.Tests.TestSet3.IPersonRepository)
]
```

## Example

Link: [https://github.com/hack2root/build/blob/master/Build.Tests/tests/UnitTest3.cs](https://github.com/hack2root/build/blob/master/Build.Tests/tests/UnitTest3.cs)

```c#
namespace Build.Tests.TestSet3
{
    public interface IPersonRepository
    {
        Person GetPerson(int personId);
    }

    public class Person
    {
        readonly IPersonRepository _personRepository;

        public Person(IPersonRepository personRepository)
        {
            _personRepository = personRepository;
        }
    }

    public class ServiceDataRepository : IPersonRepository
    {
        public ServiceDataRepository([Injection(typeof(SqlDataRepository), 2018)]IPersonRepository repository)
        {
            Repository = repository;
        }

        public IPersonRepository Repository { get; }

        public Person GetPerson(int personId)
        {
            // get the data from Web service and return Person instance.
            return new Person(this);
        }
    }

    public class SqlDataRepository : IPersonRepository
    {
        [Dependency("Ho ho ho")]
        public SqlDataRepository()
        {
        }

        [Dependency(RuntimeInstance.Singleton)]
        public SqlDataRepository(int personId)
        {
            PersinId = personId;
        }

        public int PersinId { get; }

        public Person GetPerson(int personId)
        {
            // get the data from SQL DB and return Person instance.
            return new Person(this);
        }
    }
}
```