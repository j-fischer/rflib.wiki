# Getting Started with SOQL Builder

RFLIB includes a powerful, fluent SOQL builder to help you construct dynamic queries in a safe and readable way.

> [!NOTE]
> This feature is based on the excellent [Apex SOQL Lib](https://github.com/beyond-the-cloud-dev/soql-lib) by Beyond The Cloud. RFLIB integrates a version of this library directly to provide out-of-the-box query building capabilities.
>
> **Please note that the version included in RFLIB may be behind the latest version available in the original repository.** For the most up-to-date features and documentation, please refer to the [official repository](https://github.com/beyond-the-cloud-dev/soql-lib).

## Why Use the SOQL Builder?

- **Safety**: Prevents SOQL injection attacks by automatically binding variables.
- **Readability**: Fluent API makes complex queries easy to read and understand.
- **Dynamic Queries**: Easily construct queries based on runtime conditions without messy string concatenation.
- **Mocking**: Built-in support for mocking query results in unit tests.

## Basic Usage

The entry point for the builder is the `rflib_SOQL` class.

### Simple Select

```apex
// Select Id, Name from Account where Name = 'Acme'
List<Account> accounts = rflib_SOQL.of(Account.SObjectType)
    .with(Account.Id, Account.Name)
    .whereAre(rflib_SOQL.Filter.name().equal('Acme'))
    .toList();
```

### Dynamic Conditions

```apex
rflib_SOQL query = rflib_SOQL.of(Contact.SObjectType)
    .with(Contact.Id, Contact.FirstName, Contact.LastName);

if (String.isNotBlank(searchName)) {
    query.whereAre(rflib_SOQL.Filter.name().contains(searchName));
}

if (minCreatedDate != null) {
    query.whereAre(rflib_SOQL.Filter.with(Contact.CreatedDate).greaterThan(minCreatedDate));
}

List<Contact> contacts = query.toList();
```

### Sub-Queries (Parent-Child)

```apex
// Select Id, Name, (Select Id, LastName from Contacts) from Account
List<Account> accounts = rflib_SOQL.of(Account.SObjectType)
    .with(Account.Id, Account.Name)
    .with(
        rflib_SOQL.SubQuery.of('Contacts')
            .with(Contact.Id, Contact.LastName)
    )
    .toList();
```

### Parent Fields

```apex
// Select Id, Name, Account.Name from Contact
List<Contact> contacts = rflib_SOQL.of(Contact.SObjectType)
    .with(Contact.Id, Contact.Name)
    .with('Account', Account.Name)
    .toList();
```

## Advanced Features

### Field Sets

```apex
List<Account> accounts = rflib_SOQL.of(Account.SObjectType)
    .withFieldSet('My_Field_Set')
    .toList();
```

### Aggregate Queries

```apex
// Select Count(Id) from Account
Integer count = rflib_SOQL.of(Account.SObjectType)
    .count()
    .toInteger();
```

### Mocking for Unit Tests

One of the biggest advantages of using `rflib_SOQL` is the ability to mock query results without inserting data into the database, making your tests faster.

```apex
@IsTest
static void testMyMethod() {
    // Create a mock account
    Account mockAccount = new Account(Id = rflib_ID.get(Account.SObjectType), Name = 'Mock Account');

    // Register the mock
    rflib_SOQL.setMock('myQueryIdentifier', mockAccount);

    Test.startTest();
    // Execute code that runs:
    // rflib_SOQL.of(Account.SObjectType).mockId('myQueryIdentifier')...
    Test.stopTest();
}
```

To use mocking, you must tag your query with a unique identifier using `.mockId('myQueryIdentifier')`.

## Further Reading

For a complete list of features and examples, please visit the [Apex SOQL Lib documentation](https://github.com/beyond-the-cloud-dev/soql-lib).
