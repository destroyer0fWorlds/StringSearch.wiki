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
5. Ranges are supported by using a dash '-'
   * `(IQ[between]100-200)`
### Options
The following are available operators

| URL operator  | Description   |
| ------------- | ------------- |
| `[eq]` | `==` Equal to |
| `[neq]` | `!=` Not equal to |
| `[gt]` | `>` Greater than |
| `[gte]` | `>=` Greater than or equal to |
| `[lt]` | `<` Less than |
| `[lte]` | `<=` Less than or equal to |
| `[startsw]` | Starts with |
| `[nstartsw]` | Does not start with |
| `[like]` | Like |
| `[nlike]` | Not like |
| `[endsw]` | Ends with |
| `[nendsw]` | Does not end with |
| `[between]` | Between |
| `[nbetween]` | Not between |
| `[null]` | Null |
| `[nnull]` | Not null |

The following are available logic operators

| URL operator  | Description   |
| ------------- | ------------- |
| `[and]` | And |
| `[or]` | Or |