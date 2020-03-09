# Changes
## 1.0.x.x
* Initial commit
## 1.1.x.x
* Added support for custom operators. If the default operators like [eq], [neq], [like], etc. are undesirable, you can now supply your own. Supply overrides for only the operators you wish to change. You can override operators at a global (constructor) level or at a local (method) level.

Global example:

     var filter = "(Email[%]@gmail.com)";
     var globalOverride = new Dictionary<OperatorType, string>() { { OperatorType.Like, "%" } };
     var filterResults = new Parser(globalOverride).Parse(filter);`

Local example:

     var filter1 = "(Email[%]@gmail.com)";
     var localOverride1 = new Dictionary<OperatorType, string>() { { OperatorType.Like, "%" } };

     var filter2 = "(Email[SimilarTo]@gmail.com)";
     var localOverride2 = new Dictionary<OperatorType, string>() { { OperatorType.Like, "SimilarTo" } };

     var parser = new Parser();
     var filterResults1 = parser.Parse(filter1, localOverride1);
     var filterResults2 = parser.Parse(filter2, localOverride2);

## 1.2.x.x
* Updated the internal parsing logic to allow the name and value portions of a condition to contain reserved characters: '(', ')', '[', and ']'.
Previously, this was not possible: `var filter = "(SpecialCharacterField[startsw]@#$%([)"` because of the presence of '(' and '['.

## 1.3.x.x.
* Added a default implementation of an `IConverter<T>` for the TypeSearch lib. Including the `StringSearch.Converters.TypeSearchLib` namespace will make this available.

## 2.0.x.x
* Renamed `StringSearch` to `StringSearch.Filter`.
     * Renamed `IConverter<T>` to `IFilterConverter<T>`.
* Added `StringSearch.OrderBy` to support parsing order by strings.
     * Added an `IOrderByConverter<T>` and default implementation for the TypeSearch lib.
     * Added support for supplying custom order by directions. The default values of `[asc]` and `[desc]` can be changed to custom values. This feature works the same way as what was added to the filter parser in version 1.1.x.x.