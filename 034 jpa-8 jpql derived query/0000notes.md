# JPA Part 8: Derived Queries, Pagination & Sorting, JPQL, N+1, @Modifying, @NamedQuery

> All diagrams are in [svgs/](svgs/). Several are **animated**: a coloured dot moves along the arrows (blue = request/query, green = success/result, orange = paging/update, red = delete/error), the active box lights up, and the yellow bar at the bottom explains each step.
>
> Every screenshot from the old notes (framework source, Hibernate SQL logs, H2 tables, Postman requests/responses, exceptions) is written out as text below. No content was removed.

## Table of contents
1. [Where we are: repository + service so far](#1-where-we-are-repository--service-so-far)
2. [Derived Query](#2-derived-query)
3. [Naming convention (PartTree)](#3-naming-convention-parttree)
4. [Different use cases: And, Or, comparison keywords, Delete](#4-different-use-cases-and-or-comparison-keywords-delete)
5. [Pagination and Sorting in derived queries](#5-pagination-and-sorting-in-derived-queries)
6. [JPQL](#6-jpql)
7. [JPQL query with JOIN (OneToOne, OneToMany, DTOs)](#7-jpql-query-with-join-onetoone-onetomany-dtos)
8. [N+1 problem and its solutions](#8-n1-problem-and-its-solutions)
9. [How to join many tables?](#9-how-to-join-many-tables)
10. [@Modifying annotation](#10-modifying-annotation)
11. [Understanding usage of flush and clear](#11-understanding-usage-of-flush-and-clear)
12. [Pagination and Sorting in JPQL](#12-pagination-and-sorting-in-jpql)
13. [@NamedQuery annotation](#13-namedquery-annotation)
14. [Key points](#14-key-points)
15. [Interview questions](#15-interview-questions)

---

## 1. Where we are: repository + service so far

Until now, our *repository interface* looked like this:

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

}
```

And in the service class we invoked methods that the JPA framework already provides:

```java
@Service
public class UserDetailsService {

    @Autowired
    UserDetailsRepository userDetailsRepository;

    public UserDetails saveUser(UserDetails user) {
        return userDetailsRepository.save(user);
    }

    public UserDetails findByID(Long primaryKey) {
        return userDetailsRepository.findById(primaryKey).get();
    }
}
```

---

## 2. Derived Query

Then we have something called a **Derived Query**:
- It **automatically generates queries from the method name**.
- You need to follow a **specific naming convention**.
- Derived queries are used for **GET / REMOVE** operations (and COUNT / EXISTS), but **not for INSERT/UPDATE**.
  - Insert and update are supported through `save()`.

![svg](<svgs/01-derived-query-parsing-flow.svg>)

**PartTree.java** (Spring Data source: the prefixes it recognises):

```java
private static final String QUERY_PATTERN = "find|read|get|query|search|stream";
private static final String COUNT_PATTERN = "count";
private static final String EXISTS_PATTERN = "exists";
private static final String DELETE_PATTERN = "delete|remove";
private static final Pattern PREFIX_TEMPLATE = Pattern.compile( //
        "^(" + QUERY_PATTERN + "|" + COUNT_PATTERN + "|" + EXISTS_PATTERN + "|" + DELETE_PATTERN + ")((\\p{Lu}.*?))??By");
```

---

## 3. Naming convention (PartTree)

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    List<UserDetails> findUserDetailsByName(String userName);
}
```

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name")
    private String name;

    private String phone;

    // getters and setters
}
```

The regex used internally by `PartTree` to parse method names:

![svg](<svgs/02-derived-query-naming-regex.svg>)

`"^(find|read|get|query|search|stream|count|exists|delete|remove)((\\p{Lu}.*?))??By"`

| Piece | Meaning |
|---|---|
| `^(find\|read\|get\|query\|search\|stream\|count\|exists\|delete\|remove)` | The method name must **start** with one of these values: find, read, get, etc. |
| `\p{Lu}` | An **uppercase letter** (A, B, C, …) |
| `.*?` | **0 or more characters** |
| `By` | `"By"` at the end of the (prefix) string |

So `findUserDetailsByName` → prefix `find`, subject `UserDetails` (optional, ignored), criteria `Name`. `Name` refers to the **entity field** `name`, which maps to the column `user_name`.

The query it gets translated to:

```sql
Hibernate:
    select
        ud1_0.user_id,
        ud1_0.user_name,
        ud1_0.phone
    from
        user_details ud1_0
    where
        ud1_0.user_name=?
```

---

## 4. Different use cases: And, Or, comparison keywords, Delete

![svg](<svgs/04-derived-query-examples-to-sql.svg>)

**And:**

```java
List<UserDetails> findUserDetailsByNameAndPhone(String userName, String phone);
```

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where
        ud1_0.user_name=?
        and ud1_0.phone=?
```

**Or:**

```java
List<UserDetails> findUserDetailsByNameAndPhoneOrUserId(String userName, String phone, Long id);
```

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where
        ud1_0.user_name=?
        and ud1_0.phone=?
        or ud1_0.user_id=?
```

(`And` binds tighter than `Or`: `(name = ? and phone = ?) or user_id = ?`.)

**Comparison:**

**Part.java**: the list of all keywords supported by derived query method names:

![svg](<svgs/03-derived-query-keywords.svg>)

```java
BETWEEN(2, "IsBetween", "Between"),
IS_NOT_NULL(0, "IsNotNull", "NotNull"),
IS_NULL(0, "IsNull", "Null"),
LESS_THAN("IsLessThan", "LessThan"),
LESS_THAN_EQUAL("IsLessThanEqual", "LessThanEqual"),
GREATER_THAN("IsGreaterThan", "GreaterThan"),
GREATER_THAN_EQUAL("IsGreaterThanEqual", "GreaterThanEqual"),
BEFORE("IsBefore", "Before"),
AFTER("IsAfter", "After"),
NOT_LIKE("IsNotLike", "NotLike"),
LIKE("IsLike", "Like"),
STARTING_WITH("IsStartingWith", "StartingWith", "StartsWith"),
ENDING_WITH("IsEndingWith", "EndingWith", "EndsWith"),
IS_NOT_EMPTY(0, "IsNotEmpty", "NotEmpty"),
IS_EMPTY(0, "IsEmpty", "Empty"),
NOT_CONTAINING("IsNotContaining", "NotContaining", "NotContains"),
CONTAINING("IsContaining", "Containing", "Contains"),
NOT_IN("IsNotIn", "NotIn"),
IN("IsIn", "In"),
NEAR("IsNear", "Near"),
WITHIN("IsWithin", "Within"),
REGEX("MatchesRegex", "Matches", "Regex"),
EXISTS(0, "Exists"),
TRUE(0, "IsTrue", "True"),
FALSE(0, "IsFalse", "False"),
NEGATING_SIMPLE_PROPERTY("IsNot", "Not"),
SIMPLE_PROPERTY("Is", "Equals");
```

(The number is how many method arguments the keyword consumes: `BETWEEN` takes 2, `IS_NULL` takes 0, the rest take 1.)

```java
List<UserDetails> findUserDetailsByNameIsIn(List<String> userName);
```

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where
        ud1_0.user_name in (?)
```

```java
List<UserDetails> findUserDetailsByNameLike(String userName);
```

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where
        ud1_0.user_name like ? escape '\'
```

(With `Like` you pass the wildcard yourself, e.g. `"A%"`. `StartingWith`, `EndingWith` and `Containing` add the `%` for you.)

**Delete:**

We need to add the `@Transactional` annotation (it writes to the DB).

```java
@Transactional
void deleteByName(String userName);
```

![svg](<svgs/05-derived-delete-vs-bulk-delete.svg>)

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where ud1_0.user_name=?
Hibernate:
    delete from user_details where user_id=?
Hibernate:
    delete from user_details where user_id=?
Hibernate:
    delete from user_details where user_id=?
```

A derived delete **first selects** the matching entities and then removes them **one by one** (`entityManager.remove()` per entity, so cascades and lifecycle callbacks run). Three users with that name → 1 select + 3 deletes. For a single bulk statement, use a JPQL `DELETE` with `@Modifying` (section 10).

---

## 5. Pagination and Sorting in derived queries

JPA provides **2 interfaces** to support pagination and sorting:

![svg](<svgs/06-pageable-and-sort.svg>)

| Interface | Package | Holds |
|---|---|---|
| **Pageable** | `org.springframework.data.domain` | `pageNumber` (0-based), `pageSize` (number of records per page), and optionally a `Sort` |
| **Sort** | `org.springframework.data.domain` | the fields and directions to order by |

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    List<UserDetails> findUserDetailsByNameStartingWith(String userName, Pageable page);
}
```

```java
@Service
public class UserDetailsService {

    @Autowired
    UserDetailsRepository userDetailsRepository;

    public UserDetails saveUser(UserDetails user) {
        return userDetailsRepository.save(user);
    }

    public List<UserDetails> findByNameDerived(String name) {
        Pageable pageable = PageRequest.of(0, 5); // Page 0, 5 records per page
        return userDetailsRepository.findUserDetailsByNameStartingWith(name, pageable);
    }
}
```

A `Pageable` parameter can be placed anywhere in the method signature; by convention we put it **last**.

If we need more info about the pages, we can use **`Page`** as the return type:

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    Page<UserDetails> findUserDetailsByNameStartingWith(String userName, Pageable page);
}
```

```java
public List<UserDetails> findByNameDerived(String name) {

    Pageable pageable = PageRequest.of(0, 5); // Page 0, 5 records per page

    Page<UserDetails> userDetailsPage =
        userDetailsRepository.findUserDetailsByNameStartingWith(name, pageable);

    List<UserDetails> userDetailsList = userDetailsPage.getContent();

    System.out.println("total pages: " + userDetailsPage.getTotalPages());
    System.out.println("is first page: " + userDetailsPage.isFirst());
    System.out.println("is last page: " + userDetailsPage.isLast());

    return userDetailsList;
}
```

H2 console data used for these examples:

```text
SELECT * FROM USER_DETAILS;
USER_ID | PHONE | USER_NAME
1       | 12312 | A
2       | 12312 | AB
3       | 12312 | ABC
4       | 12312 | ABCD
5       | 12312 | ABCDE
6       | 12312 | ABCDEF
(6 rows, 3 ms)
```

![svg](<svgs/07-pagination-page0-page1.svg>)

**Output for page 0** (`GET localhost:8080/api/user/byname_derived/A`):

```json
[
    { "userId": 1, "name": "A", "phone": "12312" },
    { "userId": 2, "name": "AB", "phone": "12312" },
    { "userId": 3, "name": "ABC", "phone": "12312" },
    { "userId": 4, "name": "ABCD", "phone": "12312" },
    { "userId": 5, "name": "ABCDE", "phone": "12312" }
]
```

```java
public List<UserDetails> findByNameDerived(String name) {
    Pageable pageable = PageRequest.of(1, 5); // Page 1, 5 records per page
    Page<UserDetails> userDetailsPage =
        userDetailsRepository.findUserDetailsByNameStartingWith(name, pageable);

    List<UserDetails> userDetailsList = userDetailsPage.getContent();

    System.out.println("total pages: " + userDetailsPage.getTotalPages());
    System.out.println("is first page: " + userDetailsPage.isFirst());
    System.out.println("is last page: " + userDetailsPage.isLast());

    return userDetailsList;
}
```

**Output for page 1** (`GET localhost:8080/api/user/byname_derived/A`):

```json
[
    { "userId": 6, "name": "ABCDEF", "phone": "12312" }
]
```

**Query generated** (offset/fetch, and no count query since the requested page is the last one):

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    where ud1_0.user_name like ? escape '\'
    offset ? rows
    fetch first ? rows only
total pages: 2
is first page: false
is last page: true
```

- Page 0 uses only `fetch first ? rows only`; page 1 adds `offset ? rows` (skip 5).
- A `Page<T>` normally needs an extra `select count(*)` to know the total. Spring Data skips it when the page returned **fewer rows than the page size**: then total = offset + rows = 5 + 1 = 6 → 2 pages. That's why there's no count query in this log.

**Pagination with sorting:**

```java
public List<UserDetails> findByNameDerived(String name) {
    Pageable pageable = PageRequest.of(0, 5,
            Sort.by("name").descending()); // Page 0, 5 records per page
    Page<UserDetails> userDetailsPage =
        userDetailsRepository.findUserDetailsByNameStartingWith(name, pageable);

    List<UserDetails> userDetailsList = userDetailsPage.getContent();

    System.out.println("total pages: " + userDetailsPage.getTotalPages());
    System.out.println("is first page: " + userDetailsPage.isFirst());
    System.out.println("is last page: " + userDetailsPage.isLast());

    return userDetailsList;
}
```

Output, page 0 sorted by name descending (5 records):

```json
[
    { "userId": 6, "name": "ABCDEF", "phone": "12312" },
    { "userId": 5, "name": "ABCDE", "phone": "12312" },
    { "userId": 4, "name": "ABCD", "phone": "12312" },
    { "userId": 3, "name": "ABC", "phone": "12312" },
    { "userId": 2, "name": "AB", "phone": "12312" }
]
```

**Only sorting:**

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    List<UserDetails> findUserDetailsByNameStartingWith(String userName, Sort sort);
}
```

```java
public List<UserDetails> findByNameDerived(String name) {
    return userDetailsRepository.findUserDetailsByNameStartingWith(
        name,
        Sort.by("name").descending()
    );
}
```

Output, sorted descending (all 6 rows, no paging):

```json
[
    { "userId": 6, "name": "ABCDEF", "phone": "12312" },
    { "userId": 5, "name": "ABCDE", "phone": "12312" },
    { "userId": 4, "name": "ABCD", "phone": "12312" },
    { "userId": 3, "name": "ABC", "phone": "12312" },
    { "userId": 2, "name": "AB", "phone": "12312" },
    { "userId": 1, "name": "A", "phone": "12312" }
]
```

![svg](<svgs/08-sorting-multiple-fields.svg>)

`Sort.by` accepts **multiple fields**. When multiple fields are provided, sorting is applied in order: first by the first field, and if there are duplicates, by the second field, and so on.

```java
public List<UserDetails> findByNameDerived(String name) {
    return userDetailsRepository.findUserDetailsByNameStartingWith(
        name,
        Sort.by("name", "phone").ascending()
    );
}
```

H2 console data used for this sorting example, and the output:

```text
SELECT * FROM USER_DETAILS;
USER_ID | PHONE | USER_NAME
1       | 2     | A
2       | 1     | A
3       | 3     | B
(3 rows, 3 ms)
```

```json
[
    { "userId": 2, "name": "A", "phone": "1" },
    { "userId": 1, "name": "A", "phone": "2" }
]
```

Both names are "A" (a tie), so the second field (`phone`, ascending) decides: `"1"` before `"2"`. `B` is excluded by `StartingWith("A")`.

If we need **different sorting orders for different fields**:

```java
public List<UserDetails> findByNameDerived(String name) {
    Sort sort = Sort.by(
        Sort.Order.asc("name"),
        Sort.Order.desc("phone")
    );

    return userDetailsRepository.findUserDetailsByNameStartingWith(name, sort);
}
```

With the same data, name ascending then phone **descending** gives `{userId: 1, phone: "2"}` first, then `{userId: 2, phone: "1"}`.

---

## 6. JPQL

Queries that are a little complex and can't be handled by a derived query can use **JPQL**:

- **J**ava **P**ersistence **Q**uery **L**anguage.
- Similar to SQL, but works on **entity objects** instead of the database directly.
- It's **database independent**.
- Works with **entity names and fields**, not table and column names.

**Syntax:**

![svg](<svgs/09-jpql-query-anatomy.svg>)

```java
@Query("SELECT u FROM UserDetails u WHERE u.name = :userFirstName")
/*
u:-Entity alias, returns all the fields
userDetails:-This is an entity, not a table name
u.name:-This is an entity field name, not a column name
List<user details>:-There is no strict rule for Return type:
  - you can return List or
  - Single object
But, if say there are more than one rows, but in return type,
we return Single Object, then JPQL will throw an exception
userFirstName:-Binds, method parameter with named userFirstName:- parameter in the query
*/
List<UserDetails> findByUserName(@Param("userFirstName") String userName);
```

| Part | Meaning |
|---|---|
| `u` | Entity alias; returns all the fields |
| `UserDetails` | An **entity**, not a table name |
| `u.name` | An entity **field** name, not a column name (`user_name`) |
| `:userFirstName` + `@Param("userFirstName")` | Binds the method parameter to the named parameter in the query |
| `List<UserDetails>` | No strict rule for the return type: you can return a List or a single object. But if more than one row comes back and the return type is a single object, an exception is thrown (`IncorrectResultSizeDataAccessException`) |

---

## 7. JPQL query with JOIN (OneToOne, OneToMany, DTOs)

### OneToOne

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name")
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "user_address")
    private UserAddress userAddress;

    //getters and setters
}
```

```java
@Entity
@Table(name = "user_address")
public class UserAddress {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String street;
    private String city;
    private String state;
    private String country;
    private String pinCode;

    //getters and setters
}
```

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {
    /*
    We don't specifically need to put "On" here for join,
    JPA will automatically do that
    */

    @Query("SELECT ud FROM UserDetails ud JOIN ud.userAddress ad WHERE ud.name = :userFirstName")
    List<UserDetails> findUserDetailsWithAddress(
        @Param("userFirstName") String userName
    );
}
```

![svg](<svgs/10-jpql-join-onetoone-to-sql.svg>)

Query generated for the JOIN (the `ON` condition comes from the mapping):

```sql
Hibernate:
    select
        ud1_0.user_id,
        ud1_0.user_name,
        ud1_0.phone,
        ud1_0.user_address
    from
        user_details ud1_0
    join
        user_address ua1_0
            on ua1_0.id=ud1_0.user_address
    where
        ud1_0.user_name=?
```

Output (`GET localhost:8080/api/user/byname_derived/AB`):

```json
[
    {
        "userId": 1,
        "name": "AB",
        "phone": "123",
        "userAddress": {
            "id": 1,
            "street": null,
            "city": "cityNameA",
            "state": null,
            "country": "countryNameA",
            "pinCode": null
        }
    }
]
```

### Selecting some fields from table 1 and some from table 2: `Object[]`

Now we want some fields from table 1 and some from table 2, so we return `Object[]`:

![svg](<svgs/11-jpql-projections-object-array-vs-dto.svg>)

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    @Query("SELECT ud.name, ad.country FROM UserDetails ud JOIN ud.userAddress ad WHERE ud.name = :userFirstName")
    List<Object[]> findUserDetailsWithAddress(@Param("userFirstName") String userName);
}
```

```java
public class UserDTO {

    String userName;
    String country;

    // Constructor to populate from UserDetails entity
    public UserDTO(String userName, String country) {
        this.userName = userName;
        this.country = country;
    }

    //getters and setters
}
```

```java
public List<UserDTO> findByNameDerived(String name) {

    List<Object[]> dbOutput = userDetailsRepository.findUserDetailsWithAddress(name);
    List<UserDTO> output = new ArrayList<>();

    for (Object[] val : dbOutput) {
        String userName = (String) val[0];
        String country = (String) val[1];
        UserDTO dto = new UserDTO(userName, country);
        output.add(dto);
    }

    return output;
}
```

This selects only the name + country fields into the DTO via `Object[]` (each row is an array: `val[0]` = name, `val[1]` = country).

If we don't want to use `Object[]`, we can return the **custom DTO directly** with a constructor expression:

```java
@Repository
public interface UserDetailsRepository extends
        JpaRepository<UserDetails, Long> {

    @Query("SELECT new com.conceptandcoding.learningspringboot.jpa.DTO.UserDTO(ud.name, ad.country) " +
           "FROM UserDetails ud JOIN ud.userAddress ad WHERE ud.name = :userFirstName")
    List<UserDTO> findUserDetailsWithAddress(@Param("userFirstName") String userName);
}
```

(The fully qualified class name and a matching constructor are required.)

### OneToMany

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name")
    private String name;
    private String phone;

    @OneToMany(cascade = CascadeType.ALL)
    @JoinColumn(name = "user_id") //fk in user address table
    private List<UserAddress> userAddressList = new ArrayList<>();

    //getters and setters
}
```

```java
@Entity
@Table(name = "user_address")
public class UserAddress {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String street;
    private String city;
    private String state;
    private String country;
    private String pinCode;

    //getters and setters
}
```

```java
@Query("SELECT ud FROM UserDetails ud JOIN ud.userAddressList ad WHERE ud.name = :userFirstName")
List<UserDetails> findUserDetailsWithAddress(@Param("userFirstName") String userName);
```

H2 console data, `user_details` and `user_address` tables:

```text
SELECT * FROM USER_DETAILS;
USER_ID | PHONE | USER_NAME
1       | 1234  | AA
2       | 1234  | AA
(2 rows, 2 ms)

SELECT * FROM USER_ADDRESS;
ID | USER_ID | CITY      | COUNTRY      | PIN_CODE | STATE | STREET
1  | 1       | cityNameA | countryNameA | null     | null  | null
2  | 2       | cityNameB | countryNameB | null     | null  | null
(2 rows, 1 ms)
```

Output for users with addresses (`GET localhost:8080/api/user/byname_derived/AA`):

```json
[
    {
        "userId": 1,
        "name": "AA",
        "phone": "1234",
        "userAddressList": [
            { "id": 1, "street": null, "city": "cityNameA", "state": null, "country": "countryNameA", "pinCode": null }
        ]
    },
    {
        "userId": 2,
        "name": "AA",
        "phone": "1234",
        "userAddressList": [
            { "id": 2, "street": null, "city": "cityNameB", "state": null, "country": "countryNameB", "pinCode": null }
        ]
    }
]
```

---

## 8. N+1 problem and its solutions

**Problem:**

Say one user can have many addresses, and our query can fetch more than one user. Then this problem can occur.

Say we have **N** users. JPA will hit these queries:
- **1** query to fetch all the USERS.
- For each user it fetches the ADDRESSES, so for N users it runs **N** more queries.
- So the total number of queries is **N+1**.

We need a way to hit **only 1 query** instead of N+1.

Before the solution, one question might come to mind: **what if we use EAGER initialization? Can that avoid this issue?**

**No.** EAGER initialization doesn't help when the query fetches **multiple PARENT rows** that each have **multiple CHILD rows**. EAGER works as a join when we load one parent; for multiple parents it doesn't.

In the previous video we tested EAGER with `findByID(id)`, which fetches only **1 parent** (with many children). That's fine: JPA internally drafts a JOIN query.

But when multiple parents with multiple children are involved, EAGER doesn't load everything in one query: it first fetches all the parents, then fetches the children for each parent.

```java
@Query("SELECT ud FROM UserDetails ud JOIN ud.userAddressList ad WHERE ud.name = :userFirstName")
List<UserDetails> findUserDetailsWithAddress(@Param("userFirstName") String userName);
```

![svg](<svgs/12-n-plus-1-and-fixes.svg>)

The log with the problem (2 users named "AA"):

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    join user_address ual1_0
        on ud1_0.user_id=ual1_0.user_id
    where ud1_0.user_name=?
        -- 1 query to fetch all users with name "AA": returns 2 users
Hibernate:
    select ual1_0.user_id, ual1_0.id, ual1_0.city, ual1_0.country,
           ual1_0.pin_code, ual1_0.state, ual1_0.street
    from user_address ual1_0
    where ual1_0.user_id=?
Hibernate:
    select ual1_0.user_id, ual1_0.id, ual1_0.city, ual1_0.country,
           ual1_0.pin_code, ual1_0.state, ual1_0.street
    from user_address ual1_0
    where ual1_0.user_id=?
        -- for each user it fetches all its addresses:
        -- for 2 users, 2 select queries on the child table
```

Note that the plain `JOIN` only filters; it doesn't **load** the addresses into the entities. That's why they're fetched again later (lazily, when Jackson serializes `userAddressList`).

So how do we solve the N+1 problem?

**Solution 1: JOIN FETCH (JPQL)**

```java
@Query("SELECT ud FROM UserDetails ud JOIN FETCH ud.userAddressList ad WHERE ud.name = :userFirstName")
List<UserDetails> findUserDetailsWithAddress(
    @Param("userFirstName") String userName
);
```

The generated query is now a single query with all the address columns joined in:

```sql
Hibernate:
    select
        ud1_0.user_id,
        ud1_0.user_name,
        ud1_0.phone,
        ual1_0.user_id,
        ual1_0.id,
        ual1_0.city,
        ual1_0.country,
        ual1_0.pin_code,
        ual1_0.state,
        ual1_0.street
    from
        user_details ud1_0
    join
        user_address ual1_0
            on ud1_0.user_id=ual1_0.user_id
    where
        ud1_0.user_name=?
```

Output (`GET localhost:8080/api/user/byname_derived/AA`, from a run where the data was swapped):

```json
[
    {
        "userId": 1,
        "name": "AA",
        "phone": "1234",
        "userAddressList": [
            { "id": 1, "street": null, "city": "cityNameB", "state": null, "country": "countryNameB", "pinCode": null }
        ]
    },
    {
        "userId": 2,
        "name": "AA",
        "phone": "1234",
        "userAddressList": [
            { "id": 2, "street": null, "city": "cityNameA", "state": null, "country": "countryNameA", "pinCode": null }
        ]
    }
]
```

> JOIN FETCH with a collection can return duplicate parents (one row per child). Hibernate 6 de-duplicates entity results automatically; in Hibernate 5 add `DISTINCT`. Don't combine collection JOIN FETCH with `Pageable` (paging happens in memory, with a warning).

**Solution 2: `@BatchSize(size = 10)`**

It won't make it only 1 query, but it reduces the count by dividing the child loads into batches.

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name")
    private String name;
    private String phone;

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    @BatchSize(size = 10)
    @JoinColumn(name = "user_id") //fk in user address table
    private List<UserAddress> userAddressList;

    //getters and setters
}
```

The generated queries: one for users, then one batched `IN (?, ?, ?, ...)` query for the addresses, instead of one query per user:

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone
    from user_details ud1_0
    join user_address ual1_0
        on ud1_0.user_id=ual1_0.user_id
    where ud1_0.user_name=?
Hibernate:
    select ual1_0.user_id, ual1_0.id, ual1_0.city, ual1_0.country,
           ual1_0.pin_code, ual1_0.state, ual1_0.street
    from user_address ual1_0
    where ual1_0.user_id in (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
```

(Hibernate pads the IN list to the batch size: 10 placeholders even for 2 users. With N users you get 1 + ⌈N/10⌉ queries.) `@BatchSize` also works with LAZY collections, and a global `spring.jpa.properties.hibernate.default_batch_fetch_size=10` applies it everywhere.

**Solution 3: `@EntityGraph(attributePaths = "userAddressList")`**

Used on a repository method (very helpful with derived methods). It tells JPA to fetch all the UserAddress entries along with the user details.

```java
@EntityGraph(attributePaths = "userAddressList")
List<UserDetails> findUsersBy();
```

---

## 9. How to join many tables?

It's almost the same as SQL.

Say we have:
- Table A has a one-to-many relationship with Table B.
- Table B has a one-to-many relationship with Table C.

![svg](<svgs/15-joining-many-tables.svg>)

```java
@Query("SELECT a FROM A a JOIN a.bList b JOIN b.cList c WHERE c.someProperty = :someValue")
List<A> findAWithBAndC(@Param("someValue") String someValue);
```

---

## 10. @Modifying annotation

When the `@Query` annotation is used, **by default JPA expects a SELECT query**.

If we try to use a `DELETE`, `INSERT` or `UPDATE` query with `@Query`, JPA throws this error:

```text
org.hibernate.query.IllegalSelectQueryException: Expecting a SELECT Query [org.hibernate.query.sqm.tree.select.SqmSelectStatement],
    at org.hibernate.query.sqm.internal.SqmUtil.verifyIsSelectStatement(SqmUtil.java:109) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]
    at org.hibernate.query.sqm.internal.QuerySqmImpl.verifySelect(QuerySqmImpl.java:494) ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]
```

The `@Modifying` annotation tells JPA to expect a `DELETE`, `INSERT` or `UPDATE` query with `@Query`.

Since we're updating the DB, we also need the `@Transactional` annotation.

```java
@Modifying
@Transactional
@Query("DELETE FROM UserDetails ud WHERE ud.name = :userFirstName")
void deleteByUserName(@Param("userFirstName") String userName);
```

(JPQL supports `UPDATE` and `DELETE` bulk statements; `INSERT` is only supported as `INSERT … SELECT`, or as a native query.)

---

## 11. Understanding usage of flush and clear

![svg](<svgs/13-modifying-flush-clear-persistence-context.svg>)

As we know, **flush** just pushes the persistence-context changes to the DB but **keeps** the values in the persistence context. **Clear** purges the persistence context, so the next read needs a fresh DB call.

```java
@Modifying
@Query("DELETE FROM UserDetails ud WHERE ud.name = :userFirstName")
void deleteByUserName(@Param("userFirstName") String userName);
```

```java
@Service
public class UserDetailsService {

    @Autowired
    UserDetailsRepository userDetailsRepository;

    public UserDetails saveUser(UserDetails user) {
        return userDetailsRepository.save(user);
    }

    @Transactional
    public void deleteByUserName(String name) {
        userDetailsRepository.findById(1L).get();
        userDetailsRepository.deleteByUserName(name);
        Optional<UserDetails> output = userDetailsRepository.findById(1L);
        System.out.println("output present: " + output.isPresent());
    }
}
```

**Without flush/clear:** the entity fetched into the persistence context before the delete is still returned by the 2nd `findById` (a stale cache hit), so `output present: true`:

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone,
           ua1_0.id, ua1_0.city, ua1_0.country, ua1_0.pin_code, ua1_0.state, ua1_0.street
    from user_details ud1_0
    left join user_address ua1_0
        on ua1_0.id=ud1_0.user_address_id
    where ud1_0.user_id=?
Hibernate:
    delete from user_details ud1_0
    where ud1_0.user_name=?
output present: true
```

(No second SELECT: the second `findById` was answered from the first-level cache.)

Now using **flush and clear**:

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("DELETE FROM UserDetails ud WHERE ud.name = :userFirstName")
void deleteByUserName(@Param("userFirstName") String userName);
```

```java
@Service
public class UserDetailsService {

    @Autowired
    UserDetailsRepository userDetailsRepository;

    public UserDetails saveUser(UserDetails user) {
        return userDetailsRepository.save(user);
    }

    @Transactional
    public void deleteByUserName(String name) {
        userDetailsRepository.findById(1L).get();
        userDetailsRepository.deleteByUserName(name);
        Optional<UserDetails> output = userDetailsRepository.findById(1L);
        System.out.println("output present: " + output.isPresent());
    }
}
```

**With flush/clear:** the persistence context is purged after the delete, so the 2nd `findById` hits the DB fresh, giving `output present: false`:

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone,
           ua1_0.id, ua1_0.city, ua1_0.country, ua1_0.pin_code, ua1_0.state, ua1_0.street
    from user_details ud1_0
    left join user_address ua1_0
        on ua1_0.id=ud1_0.user_address_id
    where ud1_0.user_id=?
Hibernate:
    delete from user_details ud1_0
    where ud1_0.user_name=?
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone,
           ua1_0.id, ua1_0.city, ua1_0.country, ua1_0.pin_code, ua1_0.state, ua1_0.street
    from user_details ud1_0
    left join user_address ua1_0
        on ua1_0.id=ud1_0.user_address_id
    where ud1_0.user_id=?
output present: false
```

- `flushAutomatically = true`: flush pending in-memory changes **before** the bulk query runs, so the DB sees them.
- `clearAutomatically = true`: clear the persistence context **after** the bulk query, so later reads don't return stale entities. Note that `clear()` also discards any unflushed changes, which is why the two are used together.

---

## 12. Pagination and Sorting in JPQL

Same as in derived query methods:

```java
@Query("SELECT ud FROM UserDetails ud WHERE ud.name = :userFirstName")
List<UserDetails> findUserDetails(@Param("userFirstName") String userName, Pageable pageable);
```

```java
public List<UserDetails> findByUserName(String name) {
    Pageable page = PageRequest.of(1, 5);
    return userDetailsRepository.findUserDetails(name, page);
}
```

The query generated, with offset/fetch for pagination:

```sql
Hibernate:
    select ud1_0.user_id, ud1_0.user_name, ud1_0.phone, ud1_0.user_address_id
    from user_details ud1_0
    where ud1_0.user_name=?
    offset ? rows
    fetch first ? rows only
```

(If the method returns `Page<T>`, Spring derives a count query from the JPQL; for complex queries provide one with `@Query(value = "…", countQuery = "SELECT count(ud) FROM …")`. A `Sort` / `Pageable` sort is appended as an ORDER BY.)

---

## 13. @NamedQuery annotation

We can **name** a query so that we can reuse it.

![svg](<svgs/14-named-query.svg>)

```java
@Table(name = "user_details")
@Entity
@NamedQuery(
    name = "findByUserName",
    query = "SELECT u FROM UserDetails u WHERE u.name = :userFirstName"
)
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long userId;

    @Column(name = "user_name")
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    private UserAddress userAddress;

    //getters and setters
}
```

Reusing the named query in the repository by matching `@Query(name = ...)` to the `@NamedQuery` name defined on the entity:

```java
@Query(name = "findByUserName")
List<UserDetails> findUserDetails(@Param("userFirstName") String userName, Pageable pageable);
```

Named queries are parsed and validated at startup. By convention, if a named query is called `<Entity>.<methodName>` (e.g. `UserDetails.findUserDetails`), Spring Data uses it automatically, even without `@Query(name = …)`.

---

## 14. Key points

- **Derived queries:** `prefix` (find/read/get/query/search/stream/count/exists/delete/remove) + optional subject + `By` + criteria (`And`/`Or` + keywords such as `In`, `Like`, `StartingWith`, `Between` …). Field names are **entity fields**. Use them for simple reads and deletes; inserts and updates use `save()`.
- A derived `delete…By` loads the entities, then deletes them one by one (needs `@Transactional`).
- **Pageable** = pageNumber + pageSize (+ sort); **Sort** = fields + directions (applied in order). `List` / `Slice` / `Page` return types (`Page` adds a count query).
- **JPQL:** SQL-like over entities; `:name` + `@Param`; JOINs follow mappings (no ON needed); project with `Object[]` or `SELECT new …DTO(…)`.
- **N+1:** 1 query for parents + N for children. EAGER doesn't fix it for multi-parent queries. Fixes: `JOIN FETCH`, `@BatchSize`, `@EntityGraph`.
- **@Modifying** is required for UPDATE/DELETE JPQL (+ `@Transactional`). Bulk statements bypass the persistence context, so use `flushAutomatically` / `clearAutomatically` to avoid stale reads.
- **@NamedQuery:** define on the entity, reuse via `@Query(name = …)` or the `<Entity>.<method>` convention.

---

## 15. Interview questions

**Q1. How does Spring Data JPA implement a method like `findByNameAndPhone` without code?**
At startup it creates a proxy for the repository. `PartTree` parses the method name (prefix, subject, `By`, then parts split on Or/And with keyword types) into a criteria query; invalid property names fail fast at startup. At runtime the arguments are bound in order.

**Q2. Which prefixes can a derived query start with?**
`find`, `read`, `get`, `query`, `search`, `stream` (select), `count`, `exists`, `delete`, `remove`. Between the prefix and `By` you can add `Distinct`, `First`/`Top<N>`, or any text (ignored).

**Q3. Why can't derived queries insert or update?**
The method-name grammar only describes selection criteria. Writes go through `save()` (persist/merge), or through `@Modifying @Query` for bulk updates.

**Q4. What SQL does `deleteByName` generate, and how is it different from `@Modifying @Query("DELETE …")`?**
The derived version SELECTs the matching entities and calls `remove()` for each (N DELETE statements, cascades and callbacks run, the persistence context stays consistent). The JPQL bulk delete is a single DELETE straight to the DB: fast, but it skips cascades and leaves the persistence context stale.

**Q5. List vs Slice vs Page return types?**
`List`: just the rows. `Slice`: rows + `hasNext()` (fetches size+1 rows, no count). `Page`: rows + totals (`getTotalPages`, `getTotalElements`), which needs a COUNT query (skipped when the last page is partially filled).

**Q6. How does sorting by multiple fields work?**
In order: sort by the first field; ties are broken by the second, and so on. Use `Sort.by("a","b").ascending()` for one direction, or `Sort.by(Order.asc("a"), Order.desc("b"))` for mixed directions. Property names are entity fields.

**Q7. JPQL vs native SQL?**
JPQL works on entities and fields, is DB-independent, and is validated against the model. Native queries (`nativeQuery = true`) use tables and columns and allow vendor features, but tie you to the DB and return raw rows unless mapped.

**Q8. How do you return only some columns?**
`List<Object[]>` and map by index; a constructor expression `SELECT new com.x.UserDTO(u.name, a.country)`; or a Spring Data interface/class-based projection.

**Q9. What is the N+1 problem and how do you detect it?**
One query loads N parents, then N more queries load each parent's children (lazy access or EAGER on multi-row queries). Detect it by enabling SQL logging (`spring.jpa.show-sql`, `hibernate.generate_statistics`) or with tests asserting the query count.

**Q10. Why doesn't EAGER fix N+1?**
EAGER says *when* to load, not *how*. For a query returning many parents, Hibernate runs the query and then issues a separate select per parent (or per batch) for the eager collection. Only single-entity loads (`findById`) get a join.

**Q11. JOIN FETCH vs @BatchSize vs @EntityGraph?**
JOIN FETCH: one query with the children, but can't be combined well with pagination of collections and may duplicate parent rows. @BatchSize: 1 + N/size queries, works with paging and lazy loading. @EntityGraph: declarative fetch join on a repository method, ideal for derived queries.

**Q12. Why is `@Modifying` needed, and what do flushAutomatically/clearAutomatically do?**
`@Query` assumes SELECT; without `@Modifying` an UPDATE/DELETE throws `IllegalSelectQueryException: Expecting a SELECT Query`. Bulk statements bypass the persistence context: `flushAutomatically` writes pending changes before the statement, and `clearAutomatically` clears the context after it so later reads aren't stale.

**Q13. What happens if a JPQL query declared to return a single object finds 2 rows?**
Spring Data throws `IncorrectResultSizeDataAccessException` (wrapping `NonUniqueResultException`). Return a `List`, or make the criteria unique.

**Q14. What is a @NamedQuery, and is it better than @Query?**
A query defined on the entity by name, parsed and validated at startup and reusable across repositories. `@Query` on the method is more readable and keeps the query next to its use; both are validated at startup in Spring Data.

**Q15. How do pagination and JOIN FETCH on a collection interact?**
Badly: SQL LIMIT/OFFSET would cut through child rows, so Hibernate fetches everything and paginates in memory (warning HHH90003004). Fix it by paging parent ids first and then fetching children for those ids, or by using @BatchSize / @EntityGraph without a collection fetch.
