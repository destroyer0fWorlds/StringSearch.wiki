If the [default operators](https://github.com/destroyer0fWorlds/StringSearch/wiki/Filter-string-format-and-options) do not suit your needs, you can override them with your own custom values.

As of version 1.1, you can specify your own operators as part of the parser constructor or as a method parameter on the parse method itself.

Constructor-level overrides replace the default values for the lifetime of the object.

     // Create overrides
     var globalOverride = new Dictionary<OperatorType, string>();
     globalOverride.Add(OperatorType.Like, "%");

     // Create instance of parser with custom overrides
     var filterParser = new FilterParser(globalOverride);

     // Good
     var filter1 = "(Email[%]@gmail.com)";
     var filterResults1 = filterParser.Parse(filter1);

     // Good
     var filter2 = "(Email[%]@yahoo.com)";
     var filterResults2 = filterParser.Parse(filter2);

     // Bad. [like] has been replaced and is no longer valid.
     var filter3 = "(Email[like]@outlook.com)";
     var filterResults3 = filterParser.Parse(filter3);

Method-level overrides replace the default values for a single operation.

     // Create an instance of a parser
     var filterParser = new FilterParser();

     // Good
     var filter1 = "(Email[%]@gmail.com)";
     var localOverride1 = new Dictionary<OperatorType, string>() { { OperatorType.Like, "%" } };
     var filterResults1 = filterParser.Parse(filter1, localOverride1);

     // Good
     var filter2 = "(Email[similar_to]@gmail.com)";
     var localOverride2 = new Dictionary<OperatorType, string>() { { OperatorType.Like, "similar_to" } };
     var filterResults2 = filterParser.Parse(filter2, localOverride2);

     // Bad. [like] has been replaced and is no longer valid.
     var filter3 = "(Email[like]@gmail.com)";
     var localOverride3 = new Dictionary<OperatorType, string>() { { OperatorType.Like, "resembles" } };
     var filterResults3 = filterParser.Parse(filter3, localOverride3);