# RFLIB Utilities

RFLIB includes several utility classes to help with common Apex tasks.

## String Utilities (`rflib_StringUtil`)

The `rflib_StringUtil` class provides helper methods for string manipulation and masking.

### Masking Sensitive Data

RFLIB provides a configurable way to mask sensitive data in strings, which is particularly useful for logging.

```apex
String sensitiveData = 'User email is test@example.com';
String maskedData = rflib_StringUtil.replaceWithAllMaskingRules(sensitiveData);
// Result depends on configured Custom Metadata masking rules
```

Masking rules are defined in the `rflib_Masking_Rule__mdt` Custom Metadata Type.

### Truncating Strings

Safely truncate strings to a maximum length.

```apex
String longText = 'This is a very long text...';
String truncated = rflib_StringUtil.truncateToMaxSize(longText, 10);
// Result: '...g text...' (defaults to truncating from the start/keeping the tail)

// Keep the start
String start = rflib_StringUtil.truncateToMaxSize(longText, 10, rflib_StringUtil.TruncateFrom.START);
```

### Query Helper

Convert a list of strings into a format suitable for dynamic SOQL `IN` clauses.

```apex
List<String> names = new List<String>{'Alice', 'Bob'};
String queryPart = rflib_StringUtil.convertListToStringForQuery(names);
// Result: "('Alice','Bob')"
```

## Collection Utilities (`rflib_CollectionUtil`)

The `rflib_CollectionUtil` class provides helpers for working with collections.

### Sublist

Get a portion of a list safely.

```apex
List<Object> fullList = new List<Object>{1, 2, 3, 4, 5};
List<Object> page1 = rflib_CollectionUtil.sublist(fullList, 0, 2); // [1, 2]
List<Object> page2 = rflib_CollectionUtil.sublist(fullList, 2, 2); // [3, 4]
```
