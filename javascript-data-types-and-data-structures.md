# JavaScript Data Types & Data Structures

## 1. Type System

JavaScript is **dynamically typed**.

- Variables are not bound to a specific type.
- A variable can hold values of different types.
- Types belong to values, not variables.

```js
let value = 42; // number
value = "Hello"; // string
value = true; // boolean
```

## 2. Data Types

JavaScript has **7 primitive types** and **1 non-primitive type: Object**.

### Type Classification

| Category      | Type        | Example            |
| ------------- | ----------- | ------------------ |
| Primitive     | `Undefined` | `undefined`        |
| Primitive     | `Null`      | `null`             |
| Primitive     | `Boolean`   | `true`             |
| Primitive     | `Number`    | `42`, `3.14`       |
| Primitive     | `BigInt`    | `123n`             |
| Primitive     | `String`    | `"Hello"`          |
| Primitive     | `Symbol`    | `Symbol("id")`     |
| Non-primitive | `Object`    | `{ name: "John" }` |

### typeof

| Value           | `typeof`      |
| --------------- | ------------- |
| `undefined`     | `"undefined"` |
| `null`          | `"object"` ⚠️ |
| `true`          | `"boolean"`   |
| `42`            | `"number"`    |
| `42n`           | `"bigint"`    |
| `"hello"`       | `"string"`    |
| `Symbol()`      | `"symbol"`    |
| `{}`            | `"object"`    |
| `[]`            | `"object"`    |
| `function() {}` | `"function"`  |

```js
typeof null; // "object" (historical behavior)
typeof []; // "object"
typeof {}; // "object"
typeof function () {}; // "function"
```

**Useful checks:**

```js
Array.isArray([]); // true
value === null; // check null

typeof value === "object" && value !== null;
```

## 3. Primitive Types

All primitive values are **immutable**.

### Undefined

Represents an uninitialized or missing value.

```js
let name;

console.log(name); // undefined

const user = {};
user.name; // undefined
```

### Null

Represents the intentional absence of a value.

```js
const selectedUser = null;

selectedUser === null; // true
```

⚠️ `null` and `undefined` are different primitive types.

### Boolean

Represents logical values.

```js
const isActive = true;
const isAdmin = false;
```

### Number

- Uses IEEE 754 double-precision floating-point.
- Represents integers and floating-point numbers.
- Safe integer range: `-(2 ** 53 - 1)` to `2 ** 53 - 1`.

```js
typeof 10; // "number"
typeof 10.5; // "number"

0.1 + 0.2; // 0.30000000000000004

Number.isInteger(10); // true
Number.isSafeInteger(10); // true

Number.MAX_SAFE_INTEGER; // 9007199254740991
```

Special values:

```js
Infinity - Infinity;
NaN;

typeof NaN; // "number"
NaN === NaN; // false
Number.isNaN(NaN); // true
```

### BigInt

Represents integers with arbitrary precision.

```js
const big = 9007199254740993n;

typeof big; // "bigint"

100n + 200n; // 300n

// 100n + 200; // TypeError
```

⚠️ `BigInt` and `Number` cannot be mixed in arithmetic operations without explicit conversion.

### String

- Represents textual data.
- Immutable.
- Indexed by UTF-16 code units.

```js
const name = "JavaScript";

name[0]; // "J"
name.length; // 10
name.toUpperCase(); // "JAVASCRIPT"
```

### Symbol

- Unique and immutable primitive.
- Useful for creating unique object property keys.

```js
const id1 = Symbol("id");
const id2 = Symbol("id");

id1 === id2; // false

const user = {
  [id1]: 123,
};
```

## 4. Object Wrappers

Primitive values (except `null` and `undefined`) have corresponding **Object Wrapper** types.

| Primitive | Wrapper Object |
| --------- | -------------- |
| `Boolean` | `Boolean`      |
| `Number`  | `Number`       |
| `BigInt`  | `BigInt`       |
| `String`  | `String`       |
| `Symbol`  | `Symbol`       |

### Built-in Constructors

Built-in constructors can create wrapper objects using `new`.

```js
const primitive = "Hello";

const object = new String("Hello");

typeof primitive; // "string"
typeof object; // "object"
```

### Primitive Values vs Wrapper Objects

| Expression          | Result           | `typeof`    |
| ------------------- | ---------------- | ----------- |
| `String(123)`       | `"123"`          | `"string"`  |
| `new String(123)`   | String object    | `"object"`  |
| `Number("123")`     | `123`            | `"number"`  |
| `new Number("123")` | Number object    | `"object"`  |
| `Boolean(1)`        | `true`           | `"boolean"` |
| `new Boolean(1)`    | Boolean object   | `"object"`  |
| `BigInt(123)`       | `123n`           | `"bigint"`  |
| `new BigInt(123)`   | TypeError        | —           |
| `Symbol("id")`      | Symbol primitive | `"symbol"`  |
| `new Symbol("id")`  | TypeError        | —           |

⚠️ Avoid `new String()`, `new Number()` and `new Boolean()` in normal application code.

### Automatic Boxing

JavaScript automatically wraps primitive values when accessing their properties or methods.

```js
const name = "JavaScript";

name.toUpperCase(); // "JAVASCRIPT"
name.length; // 10
```

Conceptually:

```js
// Temporary wrapper object is used
// to access the primitive's methods.
```

⚠️ `null` and `undefined` cannot be automatically boxed.

```js
null.toString(); // TypeError
undefined.toString(); // TypeError
```

### Wrapper Objects vs Primitive Values

```js
const a = "hello";
const b = new String("hello");

typeof a; // "string"
typeof b; // "object"

a === b; // false
```

⚠️ All objects are truthy, including wrapper objects containing falsy values.

```js
Boolean(false); // false
Boolean(new Boolean(false)); // true
```

## 5. Object

An object is a collection of properties (key-value pairs).

```js
const user = {
  name: "John",
  age: 25,
  isAdmin: false,
};

user.name;
user["age"];
```

### Object Properties

Property keys are either:

- `String`
- `Symbol`

### Property Types

| Data Property  | Accessor Property  |
| -------------- | ------------------ |
| Stores a value | Uses `get` / `set` |
| `value`        | `get`              |
| `writable`     | `set`              |
| `enumerable`   | `enumerable`       |
| `configurable` | `configurable`     |

```js
const user = {};

Object.defineProperty(user, "name", {
  value: "John",
  writable: false,
  enumerable: true,
  configurable: false,
});
```

### Property Descriptors

| Attribute      | Meaning                            |
| -------------- | ---------------------------------- |
| `value`        | Property value                     |
| `writable`     | Can the value be changed?          |
| `enumerable`   | Is it included in enumeration?     |
| `configurable` | Can it be deleted or reconfigured? |

💡 Properties created with object literals are normally writable, enumerable and configurable.

### Enumerable vs Non-enumerable

```js
const user = { name: "John" };

Object.defineProperty(user, "id", {
  value: 123,
  enumerable: false,
});

Object.keys(user); // ["name"]

user.id; // 123
```

| Operation                      | Enumerable own properties | Non-enumerable own properties |
| ------------------------------ | ------------------------: | ----------------------------: |
| `Object.keys()`                |                        ✅ |                            ❌ |
| `Object.values()`              |                        ✅ |                            ❌ |
| `Object.entries()`             |                        ✅ |                            ❌ |
| `for...in`                     |                        ✅ |                            ❌ |
| `Object.getOwnPropertyNames()` |                        ✅ |                            ✅ |

⚠️ `for...in` also traverses enumerable inherited properties.

## 6. Primitive vs Object

| Feature    | Primitive          | Object               |
| ---------- | ------------------ | -------------------- |
| Mutability | Immutable          | Mutable              |
| Assignment | Copies the value   | Copies the reference |
| Comparison | By value           | By identity          |
| Examples   | `string`, `number` | `array`, `function`  |

### Primitive: Copy by Value

```js
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

### Object: Copy by Reference

```js
const user1 = { name: "John" };
const user2 = user1;

user2.name = "Peter";

console.log(user1.name); // "Peter"
```

⚠️ `const` prevents reassignment, not object mutation.

```js
const user = { age: 20 };

user.age = 21; // Allowed
// user = {};  // TypeError
```

💡 Primitive values are immutable, but variables holding them can be reassigned.

## 7. Built-in Data Structures

### Indexed Collections

| Structure    | Description            | Example      |
| ------------ | ---------------------- | ------------ |
| `Array`      | Ordered collection     | `[1, 2, 3]`  |
| `TypedArray` | Typed binary data view | `Uint8Array` |

```js
const numbers = [10, 20, 30];

numbers.push(40);
numbers[0]; // 10

const bytes = new Uint8Array([10, 20, 30]);
```

⚠️ Arrays are objects, not primitive values.

### Keyed Collections

| Structure | Description                  | Example         |
| --------- | ---------------------------- | --------------- |
| `Map`     | Key-value collection         | `new Map()`     |
| `Set`     | Unique values                | `new Set()`     |
| `WeakMap` | Weak object-keyed collection | `new WeakMap()` |
| `WeakSet` | Weak object collection       | `new WeakSet()` |

```js
// Map
const users = new Map();

users.set("id", 123);
users.get("id"); // 123

// Set
const numbers = new Set([1, 2, 2, 3]);

numbers.size; // 3

// WeakMap
const metadata = new WeakMap();
const user = {};

metadata.set(user, { role: "admin" });
```

### Object vs Map

| Object                    | Map                            |
| ------------------------- | ------------------------------ |
| Keys: String / Symbol     | Keys: Any value                |
| `obj.key = value`         | `map.set(key, value)`          |
| `Object.keys()`           | `map.keys()`                   |
| No built-in size property | `map.size`                     |
| Prototype inheritance     | No inherited user-defined keys |

💡 Use `Object` for structured records and `Map` for dynamic key-value collections.

### Other Built-in Objects

| Structure     | Purpose                |
| ------------- | ---------------------- |
| `Date`        | Date and time          |
| `RegExp`      | Pattern matching       |
| `ArrayBuffer` | Raw binary data buffer |
| `DataView`    | Read/write binary data |
| `Error`       | Error representation   |

### JSON

JSON (JavaScript Object Notation) is a data interchange format.

```js
const user = { name: "John", age: 25 };

const json = JSON.stringify(user);

const parsed = JSON.parse(json);
```

## 8. Falsy Values

Only **8 values** are falsy in JavaScript.

| Value       | Type      |
| ----------- | --------- |
| `undefined` | Undefined |
| `null`      | Null      |
| `false`     | Boolean   |
| `0`         | Number    |
| `-0`        | Number    |
| `NaN`       | Number    |
| `0n`        | BigInt    |
| `""`        | String    |

Everything else is truthy, including:

```js
[];
{
}
("0");
("false");
(" ");
```

### Examples

```js
if (0) {
  // Not executed
}

if ([]) {
  // Executed
}

if ({}) {
  // Executed
}
```

💡 Empty arrays and empty objects are truthy.

⚠️ `document.all` is a legacy browser exception and is also falsy despite being object-like.
