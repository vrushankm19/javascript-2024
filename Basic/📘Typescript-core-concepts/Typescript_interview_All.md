# 📘 TypeScript Complete Interview Study Guide (Hinglish)

Ye guide specially **Senior Frontend Developer (React / Angular)** interviews ke liye banayi gayi hai. Isme har concept ko **simple Hinglish theory + syntax + code example + interview tip** ke saath explain kiya gaya hai.

---

## 1. Basic Types (`string`, `number`, `boolean`, `array`, `void`, `null`, `undefined`)

TypeScript mein har variable ko ek strict data type diya ja sakta hai taaki runtime errors compile time par hi pakde ja sakein.

```ts
let userName: string = "Vrushank";
let age: number = 28;
let isDeveloper: boolean = true;

// Arrays (2 tarike se likh sakte hain)
let skills: string[] = ["React", "Angular", "TypeScript"];
let scores: Array<number> = [90, 95, 88];

// null & undefined
let emptyValue: null = null;
let notAssigned: undefined = undefined;

// void: Jab function kuch bhi return nahi karta
function logMessage(msg: string): void {
  console.log("Log:", msg);
}
```

* **Interview Tip:** `strictNullChecks: true` (tsconfig mein) on hone par `null` aur `undefined` ko kisi `string` ya `number` variable mein directly assign nahi kar sakte — isse classic `Cannot read property of undefined` bugs bach jate hain.

---

## 2. `any` vs `unknown` (Most Asked Interview Question)

Dono mein aap kisi bhi type ki value store kar sakte ho, lekin **safety** ka bahut bada difference hai.

| Feature | `any` | `unknown` |
| :--- | :--- | :--- |
| **Type Safety** | Zero (TS checking band kar deta hai) | Full (Type-safe alternative) |
| **Direct Method Call** | Allowed (runtime crash ho sakta hai) | ❌ Error (pehle check karna padega) |
| **Best Use** | Avoid karein (sirf legacy JS migration mein) | API response, `catch` error, dynamic JSON |

```ts
// ❌ any (Unsafe)
let dataAny: any = "hello";
dataAny.toUpperCase(); // Allowed
dataAny.foo.bar();     // TS kuch nahi bolega, runtime par CRASH hoga!

// ✅ unknown (Safe)
let dataUnknown: unknown = "hello";
// dataUnknown.toUpperCase(); // ❌ Compile Error!

if (typeof dataUnknown === "string") {
  console.log(dataUnknown.toUpperCase()); // ✅ Safe after narrowing
}
```

* **Interview Tip:** Hamesha bolo *"Main `any` avoid karta hoon aur unknown data ke liye `unknown` + Type Narrowing use karta hoon."*

---

## 3. `never` Type

`never` ka matlab hai aisi value jo **kabhi occur nahi karegi**.

**2 main use cases:**
1. Aisa function jo hamesha error `throw` karta hai ya infinite loop mein chalta hai (kabhi return nahi karta).
2. `switch` statement mein **Exhaustive Check** (taaki koi naya type add karne par TS warning de).

```ts
// 1. Function never returns
function throwError(message: string): never {
  throw new Error(message);
}

// 2. Exhaustive Check in switch
type Role = "admin" | "user";

function checkRole(role: Role): string {
  switch (role) {
    case "admin": return "Full Access";
    case "user": return "Limited Access";
    default:
      const _exhaustive: never = role; // Agar naya role add hua aur case bhul gaye, yahan Error aayega!
      return _exhaustive;
  }
}
```

* **`void` vs `never`:** `void` function finish hota hai par kuch return nahi karta (`undefined`). `never` function kabhi finish hi nahi hota.

---

## 4. Tuples

Tuple ek **fixed-length array** hai jisme har position (index) ka type fixed hota hai.

```ts
// [id, name, isActive]
let userTuple: [number, string, boolean] = [1, "Vrushank", true];

// ❌ Error: galat order ya extra type
// userTuple = ["Vrushank", 1, true];

// Real-world example: React useState ek Tuple return karta hai!
// const [count, setCount]: [number, Dispatch<SetStateAction<number>>] = useState(0);

// Optional & Readonly Tuple
type Coordinates = readonly [number, number];
const puneCoords: Coordinates = [18.52, 73.85];
// puneCoords[0] = 19; // ❌ Error (readonly)
```

---

## 5. Enums

Enums named constants ka group define karne ke liye use hote hain — code readable aur bug-free banta hai.

```ts
// String Enum (Recommended — debugging mein clear value dikhti hai)
enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
}

let status: OrderStatus = OrderStatus.Shipped;

// Numeric Enum (Default 0 se start hota hai)
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right, // 3
}
```

* **Interview Tip:** Normal `enum` JavaScript compile hone par extra runtime object banata hai. Isliye modern TypeScript mein kai teams **Union Literal Types** (`type Status = "PENDING" | "SHIPPED"`) ya `as const` objects prefer karti hain.

---

## 6. Objects & Properties: Optional (`?`) & Readonly (`readonly`)

```ts
interface User {
  readonly id: number;    // Sirf read kar sakte ho, baad mein change nahi
  name: string;
  email?: string;         // Optional property (ho bhi sakti hai ya undefined)
}

const user: User = {
  id: 101,
  name: "Vrushank",
};

// user.id = 102; // ❌ Error: Cannot assign to 'id' because it is a read-only property.
user.name = "Vrushank Modi"; // ✅ Allowed
```

* **`readonly` vs `const`:** `const` variable ke reassignment ko rokta hai, jabki `readonly` object ki **property** ko change hone se rokta hai.

---

## 7. `type` vs `interface` (Bonus — Har Senior Interview Mein Aata Hai)

```ts
// interface (Objects/Classes ke liye best)
interface Animal {
  name: string;
}
// ✅ Declaration Merging (same naam ke 2 interface merge ho jate hain)
interface Animal {
  age: number;
}

// type (Unions, Primitives, Tuples, Objects sabke liye)
type ID = string | number;
type Dog = Animal & { breed: string };
```

* **Difference:**
  * `interface` ko `extends` karte hain aur usme **declaration merging** hoti hai.
  * `type` mein primitives, union (`|`), tuple, aur intersection (`&`) sab define kar sakte hain, par merge nahi hota.

---

## 8. Union (`|`) & Intersection (`&`) + Discriminated Unions

* **Union (`|`):** Value ya toh Type A **ya** Type B hogi (`OR`).
* **Intersection (`&`):** Value mein Type A **aur** Type B dono ki properties hongi (`AND`).

```ts
// Union
let userId: string | number;
userId = 101;
userId = "EMP-101";

// Intersection
type BasicInfo = { name: string };
type JobInfo = { role: string; company: string };
type Employee = BasicInfo & JobInfo;

const emp: Employee = {
  name: "Vrushank",
  role: "Senior Frontend Developer",
  company: "Capgemini",
};

// 🔥 Discriminated Union (Real API state handling)
type ApiState =
  | { status: "loading" }
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };
```

---

## 9. Type Inference & Type Narrowing

### Type Inference
Jab aap type manually nahi likhte, toh TypeScript initial value dekh kar **khud type guess** kar leta hai.
```ts
let city = "Pune"; // TS ne automatically `string` infer kar liya
// city = 123;     // ❌ Error: Type 'number' is not assignable to type 'string'
```

### Type Narrowing
Jab variable ka type Union (`string | number`) ya `unknown` ho, toh runtime check se uska **exact type confirm** karna narrowing kehlata hai.

```ts
// 1. typeof
function format(val: string | number) {
  if (typeof val === "string") return val.toUpperCase();
  return val.toFixed(2);
}

// 2. in operator
type Admin = { name: string; permissions: string[] };
type Guest = { name: string };

function printInfo(user: Admin | Guest) {
  if ("permissions" in user) {
    console.log("Admin perms:", user.permissions);
  } else {
    console.log("Guest:", user.name);
  }
}

// 3. instanceof (Classes/Date/Error ke liye)
function handleError(err: unknown) {
  if (err instanceof Error) console.log(err.message);
}

// 4. Custom Type Guard (is keyword)
function isString(val: unknown): val is string {
  return typeof val === "string";
}
```

---

## 10. Type Assertions (`as`)

Jab developer ko TypeScript se zyada pata ho ki kisi value ka exact type kya hai, tab `as` use karte hain.

```ts
// 1. DOM Element access
const input = document.getElementById("username") as HTMLInputElement;
console.log(input.value);

// 2. Non-null assertion (!) — jab pakka pata ho value null/undefined nahi hogi
const btn = document.getElementById("submit-btn")!;

// 3. `as const` — object/array ko deeply readonly + literal type banata hai
const COLORS = {
  primary: "#1B365D",
  danger: "#D32F2F",
} as const;
```

* **Warning:** Type Assertion sirf compile time par TS ko shaant karta hai, runtime par koi actual type conversion nahi hota!

---

## 11. Generics (`<T>`)

Generics ki help se aap **reusable aur type-safe** functions, interfaces, aur components bana sakte hain — bina `any` use kiye.

```ts
// 1. Basic Generic Function
function getFirstItem<T>(arr: T[]): T | undefined {
  return arr[0];
}
const num = getFirstItem<number>([10, 20, 30]); // type: number | undefined
const str = getFirstItem(["a", "b"]);           // type inferred: string | undefined

// 2. Generic Interface (API Response wrapper)
interface ApiResponse<T> {
  status: number;
  data: T;
}
const userRes: ApiResponse<{ id: number; name: string }> = {
  status: 200,
  data: { id: 1, name: "Vrushank" },
};

// 3. Generic Constraint (extends)
function getById<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find((item) => item.id === id);
}
```

---

## 12. Utility Types (Bonus — Senior Interview Favorite)

Built-in helpers jo existing types se naye types banate hain:

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type UpdateUser = Partial<User>;              // Saare fields optional
type StrictUser = Required<User>;             // Saare fields mandatory
type UserPreview = Pick<User, "id" | "name">; // Sirf id aur name
type PublicUser = Omit<User, "password">;     // password hata kar baaki sab
type FrozenUser = Readonly<User>;             // Saare fields readonly
type RoleMap = Record<string, boolean>;       // { [key: string]: boolean }
```

---

## 13. Functions, React Props, Events & Hooks Typing

### Functions Typing
```ts
// Parameters + Return Type + Optional param + Default param
function greet(name: string, greeting: string = "Hi", title?: string): string {
  return `${greeting} ${title ?? ""} ${name}`.trim();
}

// Function Type Alias
type SearchFn = (query: string) => void;
```

### React Props, Events & Hooks
```tsx
import React, { useState, useRef } from "react";

interface SearchBoxProps {
  placeholder: string;
  initialValue?: string;
  onSearch: (query: string) => void;
  children?: React.ReactNode; // Any valid JSX
}

export function SearchBox({ placeholder, initialValue = "", onSearch, children }: SearchBoxProps) {
  // useState with explicit union type
  const [query, setQuery] = useState<string>(initialValue);
  const [error, setError] = useState<string | null>(null);

  // useRef for DOM element
  const inputRef = useRef<HTMLInputElement | null>(null);

  // Input Change Event
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value);
    setError(null);
  };

  // Form Submit Event
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!query.trim()) {
      setError("Please enter a search term");
      return;
    }
    onSearch(query);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} value={query} onChange={handleChange} placeholder={placeholder} />
      <button type="submit">Search</button>
      {error && <p>{error}</p>}
      {children}
    </form>
  );
}
```

### Quick Interview Cheat Sheet: Common React Event Types
* `onChange` (input): `React.ChangeEvent<HTMLInputElement>`
* `onChange` (select): `React.ChangeEvent<HTMLSelectElement>`
* `onClick` (button): `React.MouseEvent<HTMLButtonElement>`
* `onSubmit` (form): `React.FormEvent<HTMLFormElement>`
* `onKeyDown` (input): `React.KeyboardEvent<HTMLInputElement>`