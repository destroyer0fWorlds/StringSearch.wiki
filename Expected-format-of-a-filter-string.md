### Format
1. All conditions must be enclosed in parentheses '()':
   * `(FirstName[eq]John)`
   * `(Age[gte]18)`
2. All operators must be enclosed in brackets '[]':
   * [and]
   * [or]
   * [eq]
3. Extra spaces will cause exceptions unless they only appear as part of the filter value:
   * Bad: `( Username [like  ]  johnDoe23  )[or  ]    (  Email[like]johnDoe23  )`
   * Good: `(Content[startsw]Lorem ipsum dolor sit amet)`
4. Nesting to any depth is supported
   * `(LastName[eq]Doe)[and]((FirstName[eq]John)[or](FirstName[eq]Jane))`
5. Ranges are supported by using a hyphen '-'
   * `(IQ[between]100-200)`
### Known Limitations
1. Ranges must contain one and only one hyphen. The following are not valid:
   * Too few: `(Age[between]20)`
   * Too many: `(DateOfBirth[between]01-01-1970-01-01-2020)`