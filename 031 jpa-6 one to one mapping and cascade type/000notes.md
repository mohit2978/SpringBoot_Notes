# JPA Part 6: @OneToOne Mapping, CascadeType, Eager vs Lazy, Bidirectional

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request, green = response/success, orange = update path, red = error/delete), the active box lights up, and the yellow bar at the bottom explains each step.
>
> All code, Postman requests/responses, H2 tables and Hibernate SQL logs that were screenshots are now written out as text.

## Table of contents
1. [Unidirectional @OneToOne](#1-unidirectional-onetoone)
2. [Controlling the FK with @JoinColumn](#2-controlling-the-fk-with-joincolumn)
3. [Referencing a composite key (@JoinColumns)](#3-referencing-a-composite-key-joincolumns)
4. [Controller → Service → Repository used throughout](#4-controller--service--repository-used-throughout)
5. [CascadeType: why we need it](#5-cascadetype-why-we-need-it)
6. [CascadeType.PERSIST](#6-cascadetypepersist)
7. [save(): persist or merge?](#7-save-persist-or-merge)
8. [CascadeType.MERGE](#8-cascadetypemerge)
9. [CascadeType.REMOVE](#9-cascadetyperemove)
10. [First-level cache, CascadeType.REFRESH and DETACH](#10-first-level-cache-cascadetyperefresh-and-detach)
11. [CascadeType.ALL and no cascade](#11-cascadetypeall-and-no-cascade)
12. [Cascade types cheat sheet (Department / Employee example)](#12-cascade-types-cheat-sheet-department--employee-example)
13. [Eager vs Lazy loading](#13-eager-vs-lazy-loading)
14. [The lazy-loading GET problem and its fixes](#14-the-lazy-loading-get-problem-and-its-fixes)
15. [@OneToOne bidirectional](#15-onetoone-bidirectional)
16. [Infinite recursion and how to fix it](#16-infinite-recursion-and-how-to-fix-it)
17. [Key points](#17-key-points)
18. [Interview questions](#18-interview-questions)

---

## 1. Unidirectional @OneToOne

One entity (A) references exactly one instance of another entity (B), and the reference exists **only in one direction**: from parent (A) to child (B).

Example: `UserDetails` (parent) has a `UserAddress` (child). One user has one address, but from the address you can't get back to the user details, hence **unidirectional**.

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    private UserAddress userAddress;

    // constructors, getters and setters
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

    // constructors, getters and setters
}
```

![svg](<svgs/01-unidirectional-one-to-one-tables.svg>)

Resulting tables:

| USER_DETAILS | | USER_ADDRESS |
|---|---|---|
| `ID`, **`USER_ADDRESS_ID`** (FK), `NAME`, `PHONE` | → | `ID`, `CITY`, `COUNTRY`, `PIN_CODE`, `STATE`, `STREET` |

- `@OneToOne` is placed on the side that should hold the **foreign key** (the owning side).
- By default Hibernate names the FK column **`<field_name>_id`**: here `user_address_id` in `USER_DETAILS`.
- It joins on the **primary key** of the other table (`user_address.id`).

---

## 2. Controlling the FK with @JoinColumn

For more control (a custom column name, or joining on a column other than the PK), use `@JoinColumn`:

```java
@OneToOne(cascade = CascadeType.ALL)
@JoinColumn(name = "address_id", referencedColumnName = "id")
private UserAddress userAddress;
```

This names the FK column **`address_id`** in `user_details`, joined against the **`id`** column of `user_address`.

```sql
SELECT * FROM USER_DETAILS;
-- ADDRESS_ID | ID | NAME | PHONE      (no rows, 5 ms)
```

> `referencedColumnName` pointing to a non-PK column only works if that column is unique.

---

## 3. Referencing a composite key (@JoinColumns)

![svg](<svgs/02-composite-key-join-columns.svg>)

If the child entity has a **composite key**, use `@JoinColumns` and map **every** column of that key:

```java
@OneToOne(cascade = CascadeType.ALL)
@JoinColumns({
        @JoinColumn(name = "address_street", referencedColumnName = "street"),
        @JoinColumn(name = "address_pin_code", referencedColumnName = "pinCode")
})
private UserAddress userAddress;
```

The composite key on the child side is defined with `@EmbeddedId`:

```java
@Entity
@Table(name = "user_address")
public class UserAddress {

    @EmbeddedId
    private UserAddressCK id;

    private String city;
    private String state;
    private String country;

    // getters and setters
}
```

```java
@Embeddable
public class UserAddressCK {   // must implement Serializable + equals/hashCode
    private String street;
    private String pinCode;

    // getters and setters
}
```

**How user_details looks now:**

```sql
SELECT * FROM USER_DETAILS;
-- ID | ADDRESS_PIN_CODE | ADDRESS_STREET | NAME | PHONE     (no rows, 2 ms)

SELECT * FROM USER_ADDRESS;
-- CITY | COUNTRY | PIN_CODE | STATE | STREET                (no rows, 1 ms)
```

Here `address_pin_code` and `address_street` **together** form the FK in `user_details`, referencing `pinCode` and `street` (the composite key) of `user_address`.

```sql
SELECT * FROM INFORMATION_SCHEMA.INDEX_COLUMNS;
```

| INDEX_CATALOG | INDEX_SCHEMA | INDEX_NAME | TABLE_CATALOG | TABLE_SCHEMA | TABLE_NAME | COLUMN_NAME | ORDINAL_POSITION | ORDERING_SPECIFICATION |
|---|---|---|---|---|---|---|---|---|
| USERDB | PUBLIC | PRIMARY_KEY_3 | USERDB | PUBLIC | USER_DETAILS | ID | 1 | ASC |
| USERDB | PUBLIC | CONSTRAINT_INDEX_3 | USERDB | PUBLIC | USER_DETAILS | ADDRESS_PIN_CODE | 1 | ASC |
| USERDB | PUBLIC | CONSTRAINT_INDEX_3 | USERDB | PUBLIC | USER_DETAILS | ADDRESS_STREET | 2 | ASC |
| USERDB | PUBLIC | PRIMARY_KEY_9 | USERDB | PUBLIC | USER_ADDRESS | PIN_CODE | 1 | ASC |
| USERDB | PUBLIC | PRIMARY_KEY_9 | USERDB | PUBLIC | USER_ADDRESS | STREET | 2 | ASC |

---

## 4. Controller → Service → Repository used throughout

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    UserDetailsService userDetailsService;

    @PostMapping(path = "/user")
    public UserDetails insertUser(@RequestBody UserDetails userDetails) {
        return userDetailsService.saveUser(userDetails);
    }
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
}
```

```java
@Repository
public interface UserDetailsRepository extends JpaRepository<UserDetails, Long> {
}
```

Inserting a `UserDetails` that contains a nested `userAddress` saves **both** rows, **if** the cascade type allows it (next sections).

---

## 5. CascadeType: why we need it

![svg](<svgs/03-cascade-types-overview.svg>)

"Now, before we proceed with further mappings, there is one more important thing: **CascadeType**."

The child's existence depends on the parent: if the parent is created, the child should be created; if the parent is updated, the child should be updated; if the parent is deleted, the child should be deleted.

- **Without a CascadeType, any operation on the parent does not affect the child entity.**
- **Managing child entities explicitly is error-prone.**

CascadeType tells JPA how operations on the parent propagate to the child. Options: **`ALL`, `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`**.

---

## 6. CascadeType.PERSIST

**Persisting (inserting) the parent automatically persists its associated child.** It does **not** help with updates: if both parent and child are changed and saved, only the parent's changes reach the DB (section 8).

![svg](<svgs/04-cascade-persist-insert-flow.svg>)

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.PERSIST)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

    //getters and setters
}
```

The controller (`POST /api/user` → `saveUser`), service and repository are the same as section 4 ("No change here!!").

**Request** (`POST localhost:8080/api/user`, Body → raw → JSON):

```json
{
    "name": "JohnXYZ",
    "phone": "1234567890",
    "userAddress": {
        "street": "123 Street",
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001"
    }
}
```

**Response:**

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890",
    "userAddress": {
        "id": 1,
        "street": "123 Street",
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001"
    }
}
```

We only saved `UserDetails`, but the response has the id of **both** `UserDetails` and `UserAddress`: the address was saved too.

**H2:**

```text
SELECT * FROM USER_DETAILS;
ADDRESS_ID | ID | NAME    | PHONE
1          | 1  | JohnXYZ | 1234567890         (1 row, 1 ms)

SELECT * FROM USER_ADDRESS;
ID | CITY      | COUNTRY | PIN_CODE | STATE     | STREET
1  | Bangalore | India   | 10001    | Karnataka | 123 Street      (1 row, 1 ms)
```

Both are inserted. **Hibernate SQL** (note: the address is inserted first, because its generated id is needed for `user_details.address_id`):

```sql
insert into user_address (city, country, pin_code, state, street, id) values (?, ?, ?, ?, ?, default)
insert into user_details (name, phone, address_id, id) values (?, ?, ?, default)
```

---

## 7. save(): persist or merge?

![svg](<svgs/05-save-persist-or-merge.svg>)

```java
// SimpleJpaRepository (Spring Data JPA)
@Transactional
public <S extends T> S save(S entity) {
    Assert.notNull(entity, "Entity must not be null");
    if (this.entityInformation.isNew(entity)) {
        this.entityManager.persist(entity);
        return entity;
    } else {
        return this.entityManager.merge(entity);
    }
}
```

We use the **same `save()` method to update**. Internally it checks whether the entity is new by looking at the **ID field**: no id → `persist()` (INSERT); id present (we pass it in the request body) → `merge()` (UPDATE instead of insert).

That's why **PERSIST** cascades on insert, but an update needs **MERGE**.

---

## 8. CascadeType.MERGE

**Updating the parent automatically updates its associated child data.**

"Let's first see what happens if we use only the **PERSIST** cascade type", and try to update with persist only.

```java
@Service
public class UserDetailsService {

    @Autowired
    UserDetailsRepository userDetailsRepository;

    public UserDetails saveUser(UserDetails user) {
        return userDetailsRepository.save(user);
    }

    public UserDetails updateUser(Long id, UserDetails user) {
        Optional<UserDetails> existingUser = userDetailsRepository.findById(id);
        if(existingUser.isPresent()) {
            return userDetailsRepository.save(user);   // id in body → merge()
        }
        return null;
    }
}
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    UserDetailsService userDetailsService;

    @PostMapping(path = "/user")
    public UserDetails insertUser(@RequestBody UserDetails userDetails) {
        return userDetailsService.saveUser(userDetails);
    }

    @PutMapping(path = "/user/{id}")
    public UserDetails updateUser(@PathVariable Long id, @RequestBody UserDetails userDetails) {
        return userDetailsService.updateUser(id, userDetails);
    }
}
```

![svg](<svgs/06-update-persist-only-vs-merge.svg>)

### 8.1 With PERSIST only

**1st INSERT operation:** same POST as section 6 → `USER_DETAILS: 1 | 1 | JohnXYZ | 1234567890`, `USER_ADDRESS: 1 | Bangalore | India | 10001 | Karnataka | 123 Street`.

**2nd UPDATE operation** (changes in both UserDetails and UserAddress, but **only the UserDetails changes are reflected**):

```text
PUT localhost:8080/api/user/1
{
    "id": 1,
    "name": "JohnXYZ_updated",          ← changed
    "phone": "1234567890",
    "userAddress": {
        "id": 1,
        "street": "123 Street",
        "city": "Bengaluru",            ← changed
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001"
    }
}

Response:
{ "id": 1, "name": "JohnXYZ_updated", "phone": "1234567890",
  "userAddress": { "id": 1, "street": "123 Street", "city": "Bangalore", "state": "Karnataka",
                   "country": "India", "pinCode": "10001" } }

USER_DETAILS:  ADDRESS_ID=1 | ID=1 | JohnXYZ_updated | 1234567890     ✓
USER_ADDRESS:  ID=1 | Bangalore | India | 10001 | Karnataka | 123 Street ✗ (unchanged)
```

### 8.2 With PERSIST + MERGE

For both INSERT and then UPDATE through the association, we need **both PERSIST + MERGE**:

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

    //getters and setters
}
```

**1st INSERT operation:** similar to above (both rows inserted, ids 1 and 1).

**2nd UPDATE operation** (same PUT body as above):

```text
Response:
{ "id": 1, "name": "JohnXYZ_updated", "phone": "1234567890",
  "userAddress": { "id": 1, "street": "123 Street", "city": "Bengaluru", "state": "Karnataka",
                   "country": "India", "pinCode": "10001" } }

USER_DETAILS:  ADDRESS_ID=1 | ID=1 | JohnXYZ_updated | 1234567890     ✓
USER_ADDRESS:  ID=1 | Bengaluru | India | 10001 | Karnataka | 123 Street ✓
```

Both changes are reflected.

---

## 9. CascadeType.REMOVE

**Deleting the parent automatically deletes its associated child**: both rows are removed from their tables.

![svg](<svgs/07-cascade-remove-flow.svg>)

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    UserDetailsService userDetailsService;

    @PostMapping(path = "/user")
    public UserDetails insertUser(@RequestBody UserDetails userDetails) {
        return userDetailsService.saveUser(userDetails);
    }

    @PutMapping(path = "/user/{id}")
    public UserDetails updateUser(@PathVariable Long id, @RequestBody UserDetails userDetails) {
        return userDetailsService.updateUser(id, userDetails);
    }

    @DeleteMapping("/{id}")      // note: maps to /api/{id}; "/user/{id}" would match the other endpoints
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userDetailsService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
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

    public UserDetails updateUser(Long id, UserDetails user) {
        Optional<UserDetails> existingUser = userDetailsRepository.findById(id);
        if(existingUser.isPresent()) {
            return userDetailsRepository.save(user);
        }
        return null;
    }

    public void deleteUser(Long userId) {
        userDetailsRepository.deleteById(userId);
    }
}
```

```java
@OneToOne(cascade = {CascadeType.PERSIST, CascadeType.MERGE, CascadeType.REMOVE})
@JoinColumn(name = "address_id", referencedColumnName = "id")
private UserAddress userAddress;
```

**1st INSERT operation:** similar to above. **2nd DELETE operation:** `DELETE localhost:8080/api/user/1` → **204 No Content**, and:

```text
SELECT * FROM USER_DETAILS;   ADDRESS_ID | ID | NAME | PHONE                        (no rows, 1 ms)
SELECT * FROM USER_ADDRESS;   ID | CITY | COUNTRY | PIN_CODE | STATE | STREET       (no rows, 1 ms)
```

`deleteById` first loads the entity (`findById`) and then calls `entityManager.remove()`, so the cascade can kick in. Without `REMOVE`, the address row would stay behind as an orphan.

---

## 10. First-level cache, CascadeType.REFRESH and DETACH

![svg](<svgs/08-refresh-and-detach-persistence-context.svg>)

Internally, the JPA code has access to an **`EntityManager`** object, which maintains the **persistence context** and thus handles **first-level caching** (see `this.entityManager.persist(entity)` inside `save()` above).

- Sometimes we want to **bypass the first-level cache**.
- So `EntityManager` has a method called **`refresh`**.
- For that entity, it **reads the value directly from the DB** instead of the first-level cache.

```java
// EntityManager.java
/**
 * Refresh the state of the instance from the database,
 * overwriting changes made to the entity, if any.
 * @param entity  entity instance
 * @throws IllegalArgumentException if the instance is not
 *         an entity or the entity is not managed
 * @throws TransactionRequiredException if there is no
 *         transaction when invoked on a container-managed
 *         entity manager of type <code>PersistenceContextType.TRANSACTION</code>
 * @throws EntityNotFoundException if the entity no longer
 *         exists in the database
 */
public void refresh(Object entity);
```

**CascadeType.REFRESH:** JPA re-reads not only the parent from the DB but also its associated children. When `entityManager.refresh(userDetails)` is invoked, `UserAddress` is also read fresh from the DB rather than the cache. Rarely used in practice.

**CascadeType.DETACH:** `EntityManager` also has `detach()`, which removes the given entity from the persistence context, meaning JPA no longer manages its lifecycle (changes to it are not saved). With `CascadeType.DETACH`, detaching `UserDetails` also detaches `UserAddress`.

```java
@PersistenceContext
private EntityManager entityManager;

@Transactional
public void demo(Long id) {
    UserDetails u = entityManager.find(UserDetails.class, id);
    u.setName("changed in memory");
    entityManager.refresh(u);   // name back to the DB value; with REFRESH the address too
    entityManager.detach(u);    // no longer managed; with DETACH the address too
}
```

---

## 11. CascadeType.ALL and no cascade

**`CascadeType.ALL`** means all cascade capabilities together: `PERSIST`, `MERGE`, `REMOVE`, `REFRESH` and `DETACH`. Use it carefully, especially because of `REMOVE`.

**No cascade (the default):** nothing is cascaded. Saving a parent with a new, unsaved child fails (`TransientPropertyValueException: object references an unsaved transient instance`). Deleting the parent fails if the child FK constraints exist, and updating the parent doesn't update the children. You must operate on children explicitly.

---

## 12. Cascade types cheat sheet (Department / Employee example)

*(Everything from the hand-drawn "Cascade Types in JPA (with examples)" sheet.)*

**What is cascade?**
- Cascade is used to **propagate a certain operation from a parent entity to its related child entity(ies)**.
- It is specified on relationship annotations like `@OneToOne`, `@OneToMany`, `@ManyToMany`.
- Without cascade, we have to perform operations on child entities explicitly.

**Available CascadeType values:**

| # | Type | Propagates |
|---|---|---|
| 1 | `PERSIST` | `persist()` |
| 2 | `MERGE` | `merge()` |
| 3 | `REMOVE` | `remove()` |
| 4 | `REFRESH` | `refresh()` |
| 5 | `DETACH` | `detach()` |
| 6 | `ALL` | all of the above (PERSIST + MERGE + REMOVE + REFRESH + DETACH) |
| 7 | (no cascade) | no operation is cascaded |

**Common example used for all cascade types:**

```java
// Parent: Department.java
@Entity
@Table(name = "department")
public class Department {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "department",
               cascade = { /* see each example */ },
               orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();

    // getters and setters
    // helper
    public void addEmployee(Employee e) {
        employees.add(e);
        e.setDepartment(this);
    }
}
```

```java
// Child: Employee.java
@Entity
@Table(name = "employee")
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;

    // getters and setters
}
```

**Database tables** (FK relationship: `employee.department_id → department.id`):

| department.id (PK) | name |
|---|---|
| 1 | HR |
| 2 | IT |

| employee.id (PK) | name | department_id (FK) |
|---|---|---|
| 101 | Mohit | 1 |
| 102 | Rahul | 1 |
| 201 | Amit | 2 |
| 202 | Priya | 2 |

**1) CascadeType.PERSIST.** When: we save (persist) the parent, all new (transient) children are also saved automatically.

```java
Department d = new Department();
d.setName("HR");
Employee e1 = new Employee(); e1.setName("Mohit");
Employee e2 = new Employee(); e2.setName("Rahul");
d.addEmployee(e1);
d.addEmployee(e2);
departmentRepository.save(d);   // only parent save
// @OneToMany(cascade = CascadeType.PERSIST, mappedBy = "department")
```

Result in DB: both the parent and the new children are inserted (department `1 | HR`; employees `101 | Mohit | 1`, `102 | Rahul | 1`). *Without PERSIST: the department is inserted but the employees are not (or an error occurs).*

**2) CascadeType.MERGE.** When: we merge (update) the parent, changes in the parent and its managed children are merged to the DB.

```java
// assume both exist in DB
Department d = departmentRepository.findById(1L).get();
d.setName("Human Resources");
Employee e1 = d.getEmployees().get(0);
e1.setName("Mohit Kumar");
departmentRepository.save(d);   // merge parent (the sheet writes .merge(d); Spring Data has no merge(): save() calls em.merge for existing entities)
// @OneToMany(cascade = CascadeType.MERGE, mappedBy = "department")
```

Result: the parent and children updates are merged (department `1 | Human Resources`; employees `101 | Mohit Kumar | 1`, `102 | Rahul | 1`). *Without MERGE: only the parent may be updated; children changes are ignored.*

> Precision: here `d` is loaded and **managed** inside a transaction, so Hibernate's dirty checking would flush both changes even without MERGE. Cascade MERGE matters when you merge a **detached** object graph, like the JSON body in the PUT example of section 8.

**3) CascadeType.REMOVE.** When: we remove the parent, all children are also removed.

```java
// assume dept id=1 exists
Department d = departmentRepository.findById(1L).get();
departmentRepository.delete(d);   // remove parent
// @OneToMany(cascade = CascadeType.REMOVE, mappedBy = "department", orphanRemoval = true)
```

Result: the parent and all its children are deleted: department table → (id=1 deleted); employee table → rows with `department_id=1` deleted (remaining: `201 | Amit | 2`, `202 | Priya | 2`). *Without REMOVE: an FK constraint error (cannot delete a parent because children exist), or the children remain (if the FK is nullable).*

**4) CascadeType.REFRESH.** When: we refresh the parent, the children are also reloaded from the DB.

```java
Department d = departmentRepository.findById(1L).get();
d.getEmployees().get(0).setName("Changed In Memory");
entityManager.refresh(d);   // reload from DB (the sheet writes departmentRepository.refresh(d); there is no such repository method)
// @OneToMany(cascade = CascadeType.REFRESH, mappedBy = "department")
```

Result: any in-memory changes in the children are discarded and reloaded from the DB (employee `101 | Mohit | 1`, `102 | Rahul | 1`). *Without REFRESH: only the parent is refreshed; the child keeps its in-memory changes.*

**5) CascadeType.DETACH.** When: we detach the parent, the children become detached too.

```java
Department d = departmentRepository.findById(1L).get();
entityManager.detach(d);   // or d is detached by clearing the context
// @OneToMany(cascade = CascadeType.DETACH, mappedBy = "department")
```

Result: the parent and all children are detached (no direct DB change). *Without DETACH: only the parent is detached; the children stay managed.*

**6) CascadeType.ALL.** When: applies all operations (PERSIST + MERGE + REMOVE + REFRESH + DETACH).

```java
@OneToMany(cascade = CascadeType.ALL,
           mappedBy = "department",
           orphanRemoval = true)
```

Result: whatever operation you perform on the parent is cascaded to the children. (Use carefully, especially REMOVE.)

**7) No cascade (default).** When: nothing is cascaded; you must operate on children explicitly.

```java
@OneToMany(mappedBy = "department")   // no cascade
```

Result: any in-memory changes in the children stay unsaved; deleting the parent fails if children exist; updating the parent doesn't affect the children automatically.

**Summary table**

| Cascade type | Propagates | Use case | Notes |
|---|---|---|---|
| PERSIST | `persist()` | Automatically save new children with the parent | For new entity graphs |
| MERGE | `merge()` | Propagate updates of the parent to the children | Useful when updating a detached graph |
| REMOVE | `remove()` | Delete all children when the parent is deleted | Use with care (data loss) |
| REFRESH | `refresh()` | Reload children from the DB when the parent is refreshed | Discards in-memory changes |
| DETACH | `detach()` | Detach children when the parent is detached | Useful in long conversations |
| ALL | all of the above | Common shortcut for full cascading | Most powerful |
| No cascade | none | Operate on children manually | Default behaviour |

**Important points**
- Cascade is defined on the **parent (owning) side** of the relationship.
- `orphanRemoval = true` → if a child is removed from the collection, it will be **deleted from the DB**.
- Cascade does **not** skip DB constraints (FK, NOT NULL, etc.).
- Don't use REMOVE on `@ManyToMany`: removing one side would delete rows that other entities still use.
- `CascadeType.ALL` is equivalent to `{ PERSIST, MERGE, REMOVE, REFRESH, DETACH }`.

---

## 13. Eager vs Lazy loading

![svg](<svgs/09-eager-vs-lazy-loading.svg>)

INSERT, UPDATE and REMOVE are covered by cascading. The next question is about **GET**: is the child always loaded along with the parent?

- **Eager loading:** the associated entity is loaded **immediately** with the parent. **Default for `@OneToOne` and `@ManyToOne`.**
- **Lazy loading:** the associated entity is **not** loaded immediately; it's loaded only when explicitly accessed (e.g. `userDetails.getUserAddress().getStreet()`). **Default for `@OneToMany` and `@ManyToMany`.**

Reasoning: any association to **"many"** defaults to lazy, since loading many rows with the parent when they're not needed is overhead. Any association to **"one"** defaults to eager, since a single row is cheap. Eager loading is implemented with a **left join**. Lazy loading issues a **separate select** when the child is first accessed.

Override the default explicitly:

```java
@OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
@JoinColumn(name = "address_id", referencedColumnName = "id")
private UserAddress userAddress;
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    UserDetailsService userDetailsService;

    @PostMapping(path = "/user")
    public UserDetails insertUser(@RequestBody UserDetails userDetails) {
        return userDetailsService.saveUser(userDetails);
    }

    @GetMapping("/user/{id}")
    public UserDetails fetchUser(@PathVariable Long id) {
        return userDetailsService.findByID(id);
    }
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

    public UserDetails findByID(Long primaryKey) {
        return userDetailsRepository.findById(primaryKey).get();
    }
}
```

> LAZY on a `@OneToOne` works out of the box on the **owning** side (the one with the FK: Hibernate knows the id and creates a proxy). On the **inverse** side (`mappedBy`), Hibernate can't know whether a child exists without querying, so it loads it eagerly anyway unless bytecode enhancement is enabled.

---

## 14. The lazy-loading GET problem and its fixes

![svg](<svgs/10-lazy-get-problem-and-fixes.svg>)

**Let's try testing this code:**
- **1st insert operation: success** (`POST /api/user` → `200 OK`, response with `id: 1` and the nested `userAddress` with `id: 1`).
- **2nd GET operation: failure** (`GET localhost:8080/api/user/1`):

```json
{
    "timestamp": "2024-12-31T08:44:42.478+00:00",
    "status": 500,
    "error": "Internal Server Error",
    "path": "/api/user/1"
}
```

Server log:

```text
com.fasterxml.jackson.databind.exc.InvalidDefinitionException:
No serializer found for class org.hibernate.proxy.pojo.bytebuddy.ByteBuddyInterceptor
```

With lazy loading, the `UserAddress` data isn't loaded; Hibernate puts a **lazy proxy** in the field. When Jackson builds the JSON it reaches the proxy's internal `hibernateLazyInitializer` (a `ByteBuddyInterceptor`) and doesn't know how to serialize it, so it fails.

> Why didn't INSERT fail? During insert, the data is written to the DB **and** placed in the persistence context (first-level cache) as the real object, so building the response uses that object directly; no proxy is involved.

**So, for the GET operation, how do we solve it?**

**Fix 1: `@JsonIgnore`.** It removes the `UserAddress` field from the JSON entirely, for **both** lazy and eager loading.

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    @JsonIgnore
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

    //getters and setters
}
```

`GET localhost:8080/api/user/1` →

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890"
}
```

Simple, but the client never gets any address information from this endpoint.

**Fix 2: DTO (Data Transfer Object), the clean and recommended approach.** Instead of sending the entity directly, the response is first mapped to our DTO object. Expose only what the client needs, never the whole table structure.

```java
public class UserDetailsDTO {

    private Long id;
    private String name;
    private String phone;
    private String address;

    // Constructor to populate from UserDetails entity
    public UserDetailsDTO(UserDetails userDetails) {
        this.id = userDetails.getId();
        this.name = userDetails.getName();
        this.phone = userDetails.getPhone();
        System.out.println("going to query user address here now");
        this.address = userDetails.getUserAddress() != null ?
                userDetails.getUserAddress().getStreet() : null;
    }

    //getters and setters
}
```

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

    public UserDetailsDTO toDTO() {
        return new UserDetailsDTO(this);
    }

    //getters and setters
}
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    UserDetailsService userDetailsService;

    @PostMapping(path = "/user")
    public UserDetails insertUser(@RequestBody UserDetails userDetails) {
        return userDetailsService.saveUser(userDetails);
    }

    @GetMapping("/user/{id}")
    public UserDetailsDTO fetchUser(@PathVariable Long id) {
        return userDetailsService.findByID(id).toDTO();
    }
}
```

The service is unchanged (`findByID` → `userDetailsRepository.findById(primaryKey).get()`).

`GET localhost:8080/api/user/1` →

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890",
    "address": "123 Street"
}
```

**Hibernate log** (insert, then GET):

```sql
-- Insert operation
insert into user_address (city, country, pin_code, state, street, id) values (?, ?, ?, ?, ?, default)
insert into user_details (name, phone, address_id, id) values (?, ?, ?, default)

-- During the GET call, because of LAZY, it did NOT fetch USER_ADDRESS:
select ud1_0.id, ud1_0.name, ud1_0.phone, ud1_0.address_id
from user_details ud1_0
where ud1_0.id=?

going to query user address here now      ← printed in the DTO, before getUserAddress() is invoked

-- Because of the getUserAddress() call, the DB select query hit happens:
select ua1_0.id, ua1_0.city, ua1_0.country, ua1_0.pin_code, ua1_0.state, ua1_0.street
from user_address ua1_0
where ua1_0.id=?
```

So with lazy loading, the parent is fetched first with only the **`address_id` FK value** (the proxy knows the id but has no data). Only when `toDTO()` calls `getUserAddress().getStreet()` does Hibernate issue the extra query for that id.

> The second query works here because Spring Boot's **open-in-view** (`spring.jpa.open-in-view=true`, on by default, with a startup warning) keeps the session open during the web request. With open-in-view off, call `toDTO()` inside a `@Transactional` service method, or fetch the address explicitly (`JOIN FETCH` / `@EntityGraph`), otherwise you get a `LazyInitializationException`.

---

## 15. @OneToOne bidirectional

![svg](<svgs/11-bidirectional-owner-vs-inverse.svg>)

Both entities hold a reference to each other:
- `UserDetails` has a reference to `UserAddress`: the **owner side**, which holds the foreign key in the table.
- `UserAddress` also has a reference back to `UserDetails`, but **only in the object model, not in the DB table**: the **inverse side**. No FK is created for it; it only holds an object reference to the owner.

The **table structure does not change at all** compared to unidirectional: the inverse side has no FK; the child refers to the parent only in Java.

```java
@Table(name = "user_details")
@Entity
public class UserDetails {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private UserAddress userAddress;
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

    @OneToOne(mappedBy = "userAddress", fetch = FetchType.EAGER)
    private UserDetails userDetails;
}
```

In `UserAddress`, `mappedBy = "userAddress"` (the **field name in the owner**) tells JPA to hold the reference to `UserDetails` **without creating any FK column of its own**. This gives us the capability to go **backward** from `UserAddress` to `UserDetails`.

**Created a controller and service to query the UserAddress entity:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserAddressController {

    @Autowired
    UserAddressService userDetailsService;

    @GetMapping("/user-address/{id}")
    public UserAddress fetchUser(@PathVariable Long id) {
        return userDetailsService.findByID(id);
    }
}
```

```java
@Service
public class UserAddressService {

    @Autowired
    UserAddressRepository userAddressRepository;

    public UserAddress findByID(Long primaryKey) {
        return userAddressRepository.findById(primaryKey).get();
    }
}
```

Let's observe the behaviour now.

**1st: insert operation like before, using the UserDetails controller API** (`POST localhost:8080/api/user`, same body). Response:

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890",
    "userAddress": {
        "id": 1,
        "street": "123 Street",
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001",
        "userDetails": null
    }
}
```

`"userDetails": null` because we never set the back-reference on the Java object (keep both sides in sync with a helper: `user.setUserAddress(a); a.setUserDetails(user);`).

```text
2024-12-31T16:45:04.749+05:30  INFO 39163 --- [nio-8080-exec-2] o.s.web.servlet.DispatcherServlet : Completed initialization in 1 ms
Hibernate: insert into user_address (city, country, pin_code, state, street, id) values (?, ?, ?, ?, ?, default)
Hibernate: insert into user_details (name, phone, address_id, id) values (?, ?, ?, default)
```

---

## 16. Infinite recursion and how to fix it

![svg](<svgs/12-infinite-recursion-json.svg>)

**2nd: GET call of the UserAddress controller API** (`GET localhost:8080/api/user-address/1`):

```text
…
"pinCode": "10001",
"userDetails": {
    "id": 1, "name": "JohnXYZ", "phone": "1234567890",
    "userAddress": {
        "id": 1, "street": "123 Street", "city": "Bangalore", "state": "Karnataka", "country": "India", "pinCode": "10001",
        "userDetails": {
            "id": 1, "name": "JohnXYZ", "phone": "1234567890",
            "userAddress": {
                "id": 1, "street": "123 Street", …
                    … INFINITE RECURSION
```

The JOIN query from UserAddress to UserDetails **executed successfully**:

```sql
select ua1_0.id, ua1_0.city, ua1_0.country, ua1_0.pin_code, ua1_0.state, ua1_0.street,
       ud1_0.id, ud1_0.name, ud1_0.phone
from user_address ua1_0
left join user_details ud1_0 on ua1_0.id=ud1_0.address_id
where ua1_0.id=?
```

**But the exception comes during response building:**

```text
2024-12-31T16:47:23.303+05:30  WARN 39163 --- [nio-8080-exec-4] .w.s.m.s.DefaultHandlerExceptionResolver : Ignoring exception, response committed already: org.springframework.http.converter.HttpMessageNotWritableException …
2024-12-31T16:47:23.303+05:30  WARN 39163 --- [nio-8080-exec-4] .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.http.converter.HttpMessageNotWritableException: …]
```

Why, during response construction:
1. Jackson starts serializing `UserAddress`.
2. It finds `UserDetails` inside `UserAddress` and serializes that.
3. Inside `UserDetails` it finds `UserAddress` again, and serialization keeps looping forever.

![svg](<svgs/13-fix-recursion-managed-back-vs-identityinfo.svg>)

### Option 1: @JsonManagedReference and @JsonBackReference (used together)

- `@JsonManagedReference`: on the **owning** entity's reference. Tells Jackson to go ahead and serialize the child.
- `@JsonBackReference`: on the **inverse/child** entity's reference. Tells Jackson to **skip** serializing the parent (breaks the loop).

```java
@Table(name = "user_details")
@Entity
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    @JsonManagedReference
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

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

    @OneToOne(mappedBy = "userAddress", fetch = FetchType.EAGER)
    @JsonBackReference
    private UserDetails userDetails;

    //getters and setters
}
```

**GET on the parent `UserDetails`** (`/api/user/1`):

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890",
    "userAddress": {
        "id": 1,
        "street": "123 Street",
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001"
    }
}
```

**GET on the child `UserAddress`** (`/api/user-address/1`):

```json
{
    "id": 1,
    "street": "123 Street",
    "city": "Bangalore",
    "state": "Karnataka",
    "country": "India",
    "pinCode": "10001"
}
```

Downside: GET on the parent still returns the child's data, but GET on the child **no longer includes the parent's data at all**, since it's explicitly excluded.

### Option 2: @JsonIdentityInfo

Lets you load the associated entity from **both sides** while still avoiding infinite recursion. During serialization, Jackson assigns a unique id to each entity (from a chosen property). Once an entity with that id has been serialized, Jackson recognises it and **writes only the id** instead of serializing it again.

```java
@Table(name = "user_details")
@Entity
@JsonIdentityInfo(
        generator = ObjectIdGenerators.PropertyGenerator.class,
        property = "id"          // any unique field from the entity; generally the PK
)
public class UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String phone;

    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "address_id", referencedColumnName = "id")
    private UserAddress userAddress;

    // Constructors
    public UserDetails() {
    }

    //getters and setters
}
```

```java
@Entity
@Table(name = "user_address")
@JsonIdentityInfo(
        generator = ObjectIdGenerators.PropertyGenerator.class,
        property = "id"
)
public class UserAddress {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String street;
    private String city;
    private String state;
    private String country;
    private String pinCode;

    @OneToOne(mappedBy = "userAddress", fetch = FetchType.EAGER)
    private UserDetails userDetails;

    //getters and setters
}
```

No need for `@JsonManagedReference`/`@JsonBackReference` any more.

**GET on the parent `UserDetails`** (`/api/user/1`):

```json
{
    "id": 1,
    "name": "JohnXYZ",
    "phone": "1234567890",
    "userAddress": {
        "id": 1,
        "street": "123 Street",
        "city": "Bangalore",
        "state": "Karnataka",
        "country": "India",
        "pinCode": "10001",
        "userDetails": 1
    }
}
```

**GET on the child `UserAddress`** (`/api/user-address/1`):

```json
{
    "id": 1,
    "street": "123 Street",
    "city": "Bangalore",
    "state": "Karnataka",
    "country": "India",
    "pinCode": "10001",
    "userDetails": {
        "id": 1,
        "name": "JohnXYZ",
        "phone": "1234567890",
        "userAddress": 1
    }
}
```

Both directions work without infinite recursion: the already-serialized entity is collapsed to its id. (In real APIs, **DTOs** avoid the whole problem: no entity graph is serialized at all.)

---

## 17. Key points

- `@OneToOne` goes on the side that owns the FK. The default column is `<field>_id`; use `@JoinColumn(name, referencedColumnName)` to control it, and `@JoinColumns` for a composite key (`@EmbeddedId` on the child).
- Cascade propagates EntityManager operations from parent to child: PERSIST (insert), MERGE (update), REMOVE (delete), REFRESH (re-read), DETACH (stop managing), ALL. No cascade is the default.
- `save()` = `persist()` when the id is null, `merge()` otherwise. That's why update-through-parent needs MERGE.
- Default fetch: `@OneToOne`/`@ManyToOne` EAGER; `@OneToMany`/`@ManyToMany` LAZY.
- Returning lazy entities as JSON fails (proxy). Fix with DTOs (best) or `@JsonIgnore`.
- Bidirectional: the owner has `@JoinColumn`, the inverse has `mappedBy`. The tables don't change.
- Bidirectional entities + Jackson = infinite recursion. Fix with `@JsonManagedReference`/`@JsonBackReference` (one direction only), `@JsonIdentityInfo` (both directions), or DTOs.

---

## 18. Interview questions

**Q1. In a @OneToOne, which side is the owner and why does it matter?**
The owner is the side with the FK column (`@JoinColumn`). Only changes on the owning side are written to the FK. The inverse side (`mappedBy`) is ignored for persistence, so setting only `address.setUserDetails(user)` does not link them in the DB.

**Q2. What does `mappedBy` do?**
It marks the inverse side and names the owning field (`mappedBy = "userAddress"`). No FK or join table is created for it; it only enables navigation from the child back to the parent.

**Q3. What are the cascade types, and which is the default?**
PERSIST, MERGE, REMOVE, REFRESH, DETACH and ALL. The default is none: operations on the parent don't touch the child.

**Q4. Saving the parent with a new child fails with `TransientPropertyValueException`. Why?**
The child is a new (transient) object and there's no cascade PERSIST, so Hibernate refuses to write an FK pointing to an unsaved row. Add `cascade = PERSIST` (or ALL), or save the child first.

**Q5. My PUT changes both parent and child, but only the parent is updated. Why?**
`save()` calls `merge()` because the id is present, and merge is cascaded only with `CascadeType.MERGE`. With PERSIST only, the child's changes are ignored.

**Q6. How does `SimpleJpaRepository.save()` decide between insert and update?**
`entityInformation.isNew(entity)`: id null (or a `@Version` null, or `Persistable.isNew()`) → `persist()`; otherwise → `merge()`, which first SELECTs the row.

**Q7. CascadeType.REMOVE vs orphanRemoval = true?**
REMOVE deletes the child when the **parent is deleted**. `orphanRemoval` also deletes the child when it is **disconnected** from the parent (set to null or removed from the collection) while the parent stays.

**Q8. Default fetch types, and why?**
`@OneToOne`/`@ManyToOne` are EAGER (one row is cheap). `@OneToMany`/`@ManyToMany` are LAZY (loading collections unnecessarily is expensive). Best practice is to make everything LAZY and fetch what you need per query (`JOIN FETCH`, `@EntityGraph`).

**Q9. Why does returning a lazy entity from a controller give `No serializer found for class ByteBuddyInterceptor`?**
The lazy field holds a Hibernate proxy, and Jackson tries to serialize its internals. Fixes: return DTOs (best), `@JsonIgnore`, fetch the association eagerly for that query, or register `jackson-datatype-hibernate` (`Hibernate6Module`).

**Q10. What is `LazyInitializationException`, and what does open-in-view have to do with it?**
It happens when a lazy proxy is accessed after the persistence context/session is closed. Spring Boot's `spring.jpa.open-in-view=true` keeps the session open for the whole web request, hiding the problem but holding a DB connection longer. Prefer turning it off and fetching what you need in a `@Transactional` service.

**Q11. Does LAZY work on a @OneToOne?**
On the owning side, yes (Hibernate has the FK value and creates a proxy). On the inverse `mappedBy` side, Hibernate can't know if a child exists without querying, so it's effectively eager unless bytecode enhancement is used. A common alternative is `@MapsId` (shared primary key).

**Q12. How do you avoid infinite recursion in bidirectional JSON?**
`@JsonManagedReference` on the owner + `@JsonBackReference` on the inverse (the back side is omitted), or `@JsonIdentityInfo` on both classes (repeated objects become ids), or `@JsonIgnore` on one side. Best: return DTOs.

**Q13. What does CascadeType.REFRESH do, and when would you use it?**
`entityManager.refresh(parent)` re-reads the parent from the DB, overwriting in-memory changes. With REFRESH the children are re-read too. Useful after DB triggers or stored procedures change data, or to discard unsaved changes. Rarely used.

**Q14. Why should you avoid CascadeType.REMOVE / ALL on @ManyToMany or @ManyToOne?**
The target entity is shared. Deleting one employee with cascade REMOVE on `@ManyToOne department` would delete the department that other employees still reference (FK errors or data loss).

**Q15. Unidirectional vs bidirectional: which to choose?**
Start unidirectional (simpler, no sync issues, no JSON recursion). Add the inverse side only when you really need to navigate from the child to the parent, and keep both sides in sync with helper methods.
