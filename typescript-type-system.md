# TypeScript: The Anatomy of Types

> Understanding how TypeScript describes, combines, and manipulates types.

The TypeScript Type System provides a way to describe the shape of data, define constraints, and catch type-related errors before runtime.

## Type Space vs Value Space

TypeScript operates in two distinct spaces: **Type Space** and **Value Space**.

- **Type Space:** Contains type-related declarations and expressions used by TypeScript for static type checking. These are generally erased during compilation and do not exist in the generated JavaScript.
- **Value Space:** Contains JavaScript values and runtime entities such as variables, functions, objects, and class constructors. These exist at runtime.

Some declarations can exist in both spaces simultaneously.

For example, `type` and `interface` exist only in Type Space, while `class` and `enum` can exist in both.

```ts
interface User {
  name: string;
}

type UserID = string;

class Person {
  constructor(public name: string) {}
}

const user: User = { name: "Arash" };
const person: Person = new Person("Arash");
```

| Declaration     | Type Space | Value Space |
| --------------- | ---------- | ----------- |
| `type`          | Yes        | No          |
| `interface`     | Yes        | No          |
| `class`         | Yes        | Yes         |
| `enum`          | Yes        | Yes         |
| `function`      | No         | Yes         |
| `const` / `let` | No         | Yes         |

**Important:** TypeScript can use a value to derive a type, but this does not mean that the value itself belongs to Type Space. For example, `typeof` can extract the type of an existing value in a type context.

```ts
const user = {
  name: "Arash",
};

type User = typeof user;
```

Here, `user` exists in Value Space, while `User` exists in Type Space.

## Type System Overview

```text
TypeScript Type System
│
├── 1. Basic Types
│   ├── Primitive Types
│   │   ├── string
│   │   ├── number
│   │   ├── boolean
│   │   ├── bigint
│   │   ├── symbol
│   │   ├── null
│   │   └── undefined
│   │
│   └── Special Types
│       ├── any
│       ├── unknown
│       ├── never
│       └── void
│
├── 2. Object Types
│   ├── Object Types
│   ├── Array Types
│   ├── Tuple Types
│   ├── Function Types
│   ├── Constructor Types
│   └── Index Signature Types
│
├── 3. Type Composition
│   ├── Literal Types
│   ├── Union Types
│   ├── Intersection Types
│   └── Discriminated Unions
│
├── 4. Type Definitions
│   ├── Type Aliases
│   ├── Interfaces
│   ├── Enums
│   └── Classes
│
├── 5. Generics
│   ├── Generic Functions
│   ├── Generic Interfaces
│   ├── Generic Type Aliases
│   └── Generic Classes
│
├── 6. Type Manipulation
│   ├── keyof
│   ├── typeof
│   ├── Indexed Access Types
│   ├── Conditional Types
│   ├── Mapped Types
│   ├── Template Literal Types
│   └── Utility Types
│
└── 7. Type Inference & Narrowing
    ├── Type Inference
    ├── Type Guards
    ├── Type Predicates
    ├── Control Flow Analysis
    └── Type Assertions
```

## 1. Basic Types

Basic Types include primitive types and special types used throughout TypeScript.

### Primitive Types

Primitive types represent basic JavaScript values.

| Type        | Type Space | Value Space | Example                             |
| ----------- | ---------- | ----------- | ----------------------------------- |
| `string`    | Yes        | No          | `let name: string = "Arash";`       |
| `number`    | Yes        | No          | `let age: number = 34;`             |
| `boolean`   | Yes        | No          | `let isActive: boolean = true;`     |
| `bigint`    | Yes        | No          | `let id: bigint = 100n;`            |
| `symbol`    | Yes        | No          | `let key: symbol = Symbol("id");`   |
| `null`      | Yes        | Yes         | `let value: null = null;`           |
| `undefined` | Yes        | Yes         | `let value: undefined = undefined;` |

### Special Types

Special types provide specific behaviors within the type system.

| Type      | Type Space | Value Space | Description                                              | Example                                                 |
| --------- | ---------- | ----------- | -------------------------------------------------------- | ------------------------------------------------------- |
| `any`     | Yes        | No          | Disables most type checking for a value.                 | `let user: any = "Arash";`                              |
| `unknown` | Yes        | No          | Accepts any value but requires type checking before use. | `let user: unknown = "Arash";`                          |
| `never`   | Yes        | No          | Represents a value that never occurs.                    | `function error(): never { throw new Error("Error"); }` |
| `void`    | Yes        | No          | Represents the absence of a meaningful return value.     | `function greet(): void { console.log("Hello"); }`      |

## 2. Object Types

Object Types describe the structure and properties of objects and other non-primitive values.

### Object Types

Describe an object's properties and their types.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let user: {
  name: string;
  age: number;
} = {
  name: "Arash",
  age: 34,
};
```

### Array Types

Describe arrays containing elements of a specific type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let users: string[] = ["Arash", "Sara"];

// Equivalent
let names: Array<string> = ["Arash", "Sara"];
```

### Tuple Types

Describe arrays with a fixed structure and specific types at each position.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let user: [string, number] = ["Arash", 34];
```

### Function Types

Describe a function's parameters and return type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let getUser: (id: number) => string;

getUser = (id) => `User ${id}`;
```

### Constructor Types

Describe the signature of a constructor that creates an instance.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
class User {
  constructor(public name: string) {}
}

type UserConstructor = new (name: string) => User;

const createUser = (Constructor: UserConstructor) => {
  return new Constructor("Arash");
};
```

### Index Signature Types

Describe objects whose property names follow a specified key type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let users: {
  [id: string]: string;
} = {
  user1: "Arash",
  user2: "Sara",
};
```

## 3. Type Composition

Type Composition allows us to build more specific types by combining or restricting existing types.

### Literal Types

Restrict a value to a specific literal.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let role: "admin" = "admin";
```

### Union Types

Allow a value to have one of several possible types.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let userId: string | number;

userId = "user-1";
userId = 101;
```

### Intersection Types

Combine multiple types into one type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type User = {
  name: string;
};

type Account = {
  email: string;
};

type UserAccount = User & Account;

const user: UserAccount = {
  name: "Arash",
  email: "arash@example.com",
};
```

### Discriminated Unions

Use a shared literal property to distinguish between members of a union.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type UserStatus =
  | { status: "active"; lastLogin: Date }
  | { status: "inactive"; reason: string };

function getStatus(user: UserStatus) {
  if (user.status === "active") {
    return user.lastLogin;
  }

  return user.reason;
}
```

## 4. Type Definitions

Type Definitions provide ways to declare and organize custom types and structures.

### Type Aliases

Create a name for any type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type UserID = string;

let userId: UserID = "user-1";
```

### Interfaces

Define the structure or contract of an object.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
interface User {
  name: string;
  age: number;
}

const user: User = {
  name: "Arash",
  age: 34,
};
```

### Enums

Define a set of named constants.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
enum UserRole {
  Admin,
  Customer,
  Guest,
}

let role: UserRole = UserRole.Admin;
```

### Classes

Define objects with properties, methods, and constructors. A class name can also be used as the type of its instances.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
class User {
  constructor(public name: string) {}

  greet(): string {
    return `Hello, ${this.name}`;
  }
}

const user: User = new User("Arash");
```

## 5. Generics

Generics allow types and functions to work with different types through type parameters.

### Generic Functions

Define functions that work with different types.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
function getValue<T>(value: T): T {
  return value;
}

getValue<string>("Arash");
getValue<number>(34);
```

### Generic Interfaces

Define interfaces that accept type parameters.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
interface Response<T> {
  data: T;
}

const userResponse: Response<string> = {
  data: "Arash",
};
```

### Generic Type Aliases

Define reusable type aliases with type parameters.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type UserData<T> = {
  data: T;
};

const user: UserData<string> = {
  data: "Arash",
};
```

### Generic Classes

Define classes that work with different types.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
class Storage<T> {
  constructor(public value: T) {}
}

const userStorage = new Storage<string>("Arash");
```

## 6. Type Manipulation

Type Manipulation allows us to derive new types from existing types.

### `keyof`

Creates a union of an object's property keys.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type User = {
  name: string;
  age: number;
};

type UserKeys = keyof User;

// "name" | "age"
```

### `typeof`

Extracts the type of an existing value in a type context.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
const user = {
  name: "Arash",
  age: 34,
};

type User = typeof user;
```

### Indexed Access Types

Extract the type of a specific property from another type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type User = {
  name: string;
  age: number;
};

type UserName = User["name"];

// string
```

### Conditional Types

Select a type based on a condition.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type UserType<T> = T extends string ? string : number;

type A = UserType<string>; // string
type B = UserType<boolean>; // number
```

### Mapped Types

Create new types by transforming the properties of an existing type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type User = {
  name: string;
  age: number;
};

type OptionalUser = {
  [K in keyof User]?: User[K];
};
```

### Template Literal Types

Create string literal types using template literal syntax.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
type UserID = `user-${number}`;

let id: UserID = "user-101";
```

### Utility Types

Provide built-in helpers for transforming existing types.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
interface User {
  name: string;
  age: number;
}

type OptionalUser = Partial<User>;
type ReadonlyUser = Readonly<User>;
type UserName = Pick<User, "name">;
type UserWithoutAge = Omit<User, "age">;
```

## 7. Type Inference & Narrowing

TypeScript can infer types automatically and narrow them based on the code's control flow.

### Type Inference

TypeScript automatically determines a variable's type from its initial value.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
let userName = "Arash";

// Inferred as string
```

### Type Guards

Use runtime checks to narrow a type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
function getUserId(id: string | number) {
  if (typeof id === "string") {
    return id.toUpperCase();
  }

  return id.toFixed();
}
```

### Type Predicates

Create custom functions that tell TypeScript whether a value has a specific type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | Yes         |

```ts
function isString(value: unknown): value is string {
  return typeof value === "string";
}

if (isString("Arash")) {
  console.log("Valid string");
}
```

### Control Flow Analysis

TypeScript analyzes the code's execution paths to determine a variable's type.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
function getUserName(user: string | null) {
  if (user === null) {
    return "Guest";
  }

  return user.toUpperCase();
}
```

### Type Assertions

Tell TypeScript to treat a value as a specific type without performing a runtime check.

| Type Space | Value Space |
| ---------- | ----------- |
| Yes        | No          |

```ts
const input = document.getElementById("username") as HTMLInputElement;

input.value = "Arash";
```
