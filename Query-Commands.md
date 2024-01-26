# Summary
The application command `/query` is used for more advanced querying functionality than the `/card` command can provide. For all intents and purposes, the output and behavior of this command mimics that of the `/card` command very closely, but the input and manner in which the user interacts with the command differs.

# Filters
Similar to the `/card` command, the `/query` command boasts a robust suite of filters that can be used to narrow down the cards that will be returned for a given search. All of the filters have both a "verbose" and "shorthand" notation, and both are treated identically for the purposes of querying. Whichever notation is used, the corresponding card property tied to each filter is listed below. The associated graphics that follow help identify which aspects of the cards each property is bound to.

| Card Property  | Verbose Filter | Shorthand Filter | Graphic Label |
| :---:          | :---:          | :---:            | :---:         |
| AuthorId       | authorid       | au               | -             |
| Boost          | boost          | b                | 1             |
| Cost           | cost           | co               | 2             |
| Classification | classification | cl               | 3             |
| GroupId        | groupid        | gi               | -             |
| Id             | id             | d                | -             |
| Incomplete     | incomplete     | i                | -             |
| Name           | name           | n                | 4             |
| Official       | official       | o                | -             |
| PackIds        | packid         | pi               | -             |
| Resource       | resource       | re               | 5             |
| Rules          | rules          | ru               | 6             |
| SetIds         | setid          | si               | -             |
| Special        | special        | sp               | 7             |
| Subname        | subname        | sn               | 8             |
| Traits         | traits         | tr               | 9             |
| Type           | type           | ty               | 10            |

![38010](https://github.com/UnicornSnuggler/Cerebro/assets/10764837/c25c3c8c-3e28-40b6-a902-228753f60d30)
![40201](https://github.com/UnicornSnuggler/Cerebro/assets/10764837/74dd85d5-aa6a-40d9-bbba-757942c32249)

# Filter Comparators
Multiple filters can be linked together in ways that create more advanced queries. Cerebro's query syntax supports three symbols that represent comparator operations:
* `&` — An `AND` operator. When two filters are joined by a `&`, **both** of those filters must be true for a given card to be returned as a result.
* `|` — An `OR` operator. When two filters are joined by a `|`, as long as at least **one** of those filters is true, a given card will be returned as a result.
* `-` — A negation operator. When a filter is prefixed by a `-`, the filter must be **false** for a given card to be returned as a result.

# Filter Grouping
Each of the comparators is powerful in their own right, but they can also be coupled with `(` and `)` as a means of grouping multiple filters together. In doing so, one can create dynamic combinations of affirmative and negative filter chains and fully flesh out the granularity of their queries.

# Validation
The following rules and stipulations apply for all queries being made with the `/query` command:
1. All filters must be either verbose or shorthand, followed by a colon, followed by the value enclosed in quotation marks. Example: `filter:"Value"`
2. All filters must be preceded by nothing, `(`, `&`, `|`, or `-`.
3. All filters must be followed by nothing, `)`, `&`, or `|`.
4. All `(` must have a corresponding `)` in an appropriate place within the query.
5. All `(` must be preceded by nothing, `(`, `&`, `|`, or `-`.
6. All `)` must be followed by nothing, `)`, `&`, or `|`.

A debugging feature is available for users to validate their queries against the above stipulations. This functionality is activated by setting the `validate` flag to `True`. When this flag is set, the query will be processed and parsed for validity, and the user will receive a message in response telling them what, if anything, is amiss with their query. This functionality is actively being worked on for the sake of more useful error messages.

# Examples
Listed below are some example queries written out in query syntax, paired with explanations regarding what those queries are attempting to achieve.

| Query Syntax | Explanation |
| :---:        | :---:       |
| `classification:"Aggression" & type:"Event" & (cost:"3" \| cost:"4")` | Returns all Aggression Events that have a printed resource cost of either 3 or 4. |
| `(classification:"Leadership" \| classification:"Protection") & (traits:"Defender" \| traits:"Spy")` | Returns all Leadership and Protection cards that have either the ***Defender*** or ***Spy*** traits. |
| `classification:"'Pool" & -(type:"Ally" \| type:"Player Side Scheme")` | Returns all 'Pool cards that aren't Allies or Player Side Schemes. |
| `name:"Spider" & -traits:"WebWarrior" & (((classification:"Basic" \| classification:"Justice") & type:"Ally") \| type:"Hero")` | Returns all cards that are either a Hero, Basic Ally, or Justice Ally that have "Spider" in their name and do **not** possess the ***Web-Warrior*** trait. |