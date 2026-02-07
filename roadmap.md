# 🗺️ ROADMAP BELAJAR JAVASCRIPT LENGKAP

## 📋 Gambaran Umum

```
┌─────────────────────────────────────────────────────────────────────┐
│                    JAVASCRIPT LEARNING PATH                        │
├─────────────────────────────────────────────────────────────────────┤
│  Level 1: Fundamental (4-6 minggu)                                 │
│     ↓                                                               │
│  Level 2: Intermediate (4-6 minggu)                                │
│     ↓                                                               │
│  Level 3: DOM & Browser (3-4 minggu)                               │
│     ↓                                                               │
│  Level 4: Asynchronous JS (3-4 minggu)                             │
│     ↓                                                               │
│  Level 5: Advanced Concepts (4-6 minggu)                           │
│     ↓                                                               │
│  Level 6: Modern JS & Tools (3-4 minggu)                           │
│     ↓                                                               │
│  Level 7: Projects & Specialization (ongoing)                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📚 LEVEL 1: FUNDAMENTAL JAVASCRIPT

### ⏱️ Estimasi: 4-6 Minggu

### 1.1 Pengenalan JavaScript

```javascript
// Apa yang harus dipelajari:
□ Sejarah JavaScript (ES5, ES6+)
□ Cara kerja JavaScript di browser
□ JavaScript Engine (V8, SpiderMonkey)
□ Setup environment (Browser Console, VS Code)
```

> 📝 **NOTES:**
>
> - JavaScript ≠ Java (ini bahasa yang berbeda!)
> - JS adalah bahasa interpreted, bukan compiled
> - Mulai dengan browser console untuk eksperimen cepat

### 1.2 Variabel & Tipe Data

```javascript
// Deklarasi Variabel
var nama = "John"; // ❌ Hindari (legacy)
let umur = 25; // ✅ Untuk nilai yang berubah
const PI = 3.14; // ✅ Untuk konstanta

// Tipe Data Primitif
let string = "Hello"; // String
let number = 42; // Number
let decimal = 3.14; // Number (JS tidak bedakan int/float)
let boolean = true; // Boolean
let kosong = null; // Null
let belumDiisi; // Undefined
let simbol = Symbol("id"); // Symbol
let bigInt = 9007199254740991n; // BigInt

// Tipe Data Reference
let array = [1, 2, 3];
let object = { nama: "John", umur: 25 };
let fungsi = function () {};
```

> 📝 **NOTES:**
>
> - Selalu gunakan `const` by default, `let` jika perlu reassign
> - `typeof null` menghasilkan "object" (ini bug JavaScript sejak awal!)
> - JavaScript adalah dynamically typed language

### 1.3 Operator

```javascript
// Checklist operator yang harus dikuasai:
□ Arithmetic: + - * / % **
□ Assignment: = += -= *= /= %=
□ Comparison: == === != !== > < >= <=
□ Logical: && || !
□ Ternary: kondisi ? true : false
□ Nullish Coalescing: ??
□ Optional Chaining: ?.
```

```javascript
// Contoh penting
console.log(5 == "5"); // true (loose equality)
console.log(5 === "5"); // false (strict equality)

// Nullish Coalescing
let nama = null ?? "Default"; // "Default"
let kosong = "" ?? "Default"; // "" (string kosong bukan null/undefined)

// Optional Chaining
let user = {};
console.log(user?.alamat?.kota); // undefined (tidak error!)
```

> 📝 **NOTES:**
>
> - SELALU gunakan `===` bukan `==` untuk menghindari type coercion
> - `??` berbeda dengan `||` → `||` treat "", 0, false sebagai falsy

### 1.4 Control Flow

```javascript
// If-Else Statement
if (kondisi) {
  // kode
} else if (kondisiLain) {
  // kode
} else {
  // kode
}

// Switch Statement
switch (nilai) {
  case 1:
    console.log("Satu");
    break;
  case 2:
    console.log("Dua");
    break;
  default:
    console.log("Lainnya");
}

// Truthy & Falsy Values - PENTING!
// Falsy: false, 0, "", null, undefined, NaN
// Truthy: semua yang bukan falsy
```

### 1.5 Loops

```javascript
// For Loop
for (let i = 0; i < 5; i++) {
  console.log(i);
}

// While Loop
let i = 0;
while (i < 5) {
  console.log(i);
  i++;
}

// Do-While Loop
let j = 0;
do {
  console.log(j);
  j++;
} while (j < 5);

// For...of (untuk iterable: array, string)
for (let item of [1, 2, 3]) {
  console.log(item);
}

// For...in (untuk object properties)
for (let key in { a: 1, b: 2 }) {
  console.log(key);
}
```

> 📝 **NOTES:**
>
> - Gunakan `for...of` untuk array, `for...in` untuk object
> - Hati-hati infinite loop pada while!
> - `break` untuk keluar loop, `continue` untuk skip iterasi

### 1.6 Functions Dasar

```javascript
// Function Declaration
function sapa(nama) {
  return `Halo, ${nama}!`;
}

// Function Expression
const sapa2 = function (nama) {
  return `Halo, ${nama}!`;
};

// Arrow Function
const sapa3 = (nama) => `Halo, ${nama}!`;

// Default Parameters
function greet(nama = "Guest") {
  return `Halo, ${nama}!`;
}

// Rest Parameters
function jumlahkan(...angka) {
  return angka.reduce((a, b) => a + b, 0);
}
```

> 📝 **NOTES:**
>
> - Function Declaration di-hoist, Function Expression tidak
> - Arrow function tidak punya `this` sendiri (penting untuk OOP nanti!)
> - Satu function sebaiknya melakukan satu hal saja (Single Responsibility)

---

## 📚 LEVEL 2: INTERMEDIATE JAVASCRIPT

### ⏱️ Estimasi: 4-6 Minggu

### 2.1 Array Methods (SANGAT PENTING!)

```javascript
const numbers = [1, 2, 3, 4, 5];
const users = [
  { nama: "John", umur: 25 },
  { nama: "Jane", umur: 30 },
  { nama: "Bob", umur: 20 },
];

// ============ WAJIB DIKUASAI ============

// forEach - loop tanpa return
numbers.forEach((num) => console.log(num));

// map - transformasi setiap element
const doubled = numbers.map((num) => num * 2);
// [2, 4, 6, 8, 10]

// filter - memfilter element
const genap = numbers.filter((num) => num % 2 === 0);
// [2, 4]

// find - cari satu element
const user = users.find((u) => u.nama === "John");
// { nama: "John", umur: 25 }

// findIndex - cari index element
const index = users.findIndex((u) => u.nama === "John");
// 0

// some - cek apakah ada yang memenuhi kondisi
const adaYangDewasa = users.some((u) => u.umur >= 21);
// true

// every - cek apakah semua memenuhi kondisi
const semuaDewasa = users.every((u) => u.umur >= 21);
// false

// reduce - akumulasi nilai
const total = numbers.reduce((acc, curr) => acc + curr, 0);
// 15

// includes - cek keberadaan element
numbers.includes(3); // true

// sort - mengurutkan
const sorted = [...numbers].sort((a, b) => a - b); // ascending
const sortedDesc = [...numbers].sort((a, b) => b - a); // descending

// ============ MUTATING METHODS ============
// push, pop, shift, unshift, splice - mengubah array asli!
```

> 📝 **NOTES:**
>
> - `map`, `filter`, `reduce` adalah "The Holy Trinity" - kuasai ini!
> - Bedakan method yang mutate vs yang return array baru
> - Gunakan spread operator `[...arr]` untuk copy array sebelum sort

### 2.2 Object Manipulation

```javascript
const person = {
  nama: "John",
  umur: 25,
  alamat: {
    kota: "Jakarta",
    kodePos: "12345",
  },
};

// Object Methods
Object.keys(person); // ["nama", "umur", "alamat"]
Object.values(person); // ["John", 25, {...}]
Object.entries(person); // [["nama", "John"], ["umur", 25], ...]

// Spread Operator
const personCopy = { ...person };
const personUpdated = { ...person, umur: 26 };

// Destructuring
const { nama, umur } = person;
const {
  alamat: { kota },
} = person; // nested destructuring

// Computed Property Names
const key = "dinamis";
const obj = { [key]: "nilai" }; // { dinamis: "nilai" }

// Object.assign
const merged = Object.assign({}, person, { pekerjaan: "Developer" });

// Optional Chaining & Nullish Coalescing
const kodePos = person?.alamat?.kodePos ?? "Tidak ada";
```

> 📝 **NOTES:**
>
> - Spread operator melakukan shallow copy, bukan deep copy!
> - Untuk deep copy: `JSON.parse(JSON.stringify(obj))` atau library
> - Destructuring sangat berguna untuk clean code

### 2.3 String Methods

```javascript
const str = "Hello World";

// Essential String Methods
str.length; // 11
str.toUpperCase(); // "HELLO WORLD"
str.toLowerCase(); // "hello world"
str.trim(); // Hapus whitespace
str.split(" "); // ["Hello", "World"]
str.includes("World"); // true
str.startsWith("Hello"); // true
str.endsWith("World"); // true
str.replace("World", "JS"); // "Hello JS"
str.slice(0, 5); // "Hello"
str.substring(0, 5); // "Hello"
str.indexOf("World"); // 6
str.charAt(0); // "H"

// Template Literals
const nama = "John";
const greeting = `Halo, ${nama}!
Ini bisa multi-line.`;

// Padding
"5".padStart(3, "0"); // "005"
"5".padEnd(3, "0"); // "500"
```

### 2.4 Scope & Hoisting

```javascript
// ============ SCOPE ============

// Global Scope
var globalVar = "Saya global";

function contohScope() {
  // Function Scope
  var functionVar = "Saya di function";

  if (true) {
    // Block Scope
    let blockLet = "Saya di block";
    const blockConst = "Saya juga di block";
    var blockVar = "Saya bukan block scope!"; // var tidak block scope
  }

  console.log(blockVar); // ✅ Bisa diakses
  console.log(blockLet); // ❌ Error: not defined
}

// ============ HOISTING ============

// Function Declaration - fully hoisted
sayHello(); // ✅ Bisa dipanggil
function sayHello() {
  console.log("Hello!");
}

// var - hoisted tapi undefined
console.log(x); // undefined (tidak error, tapi undefined)
var x = 5;

// let/const - hoisted tapi di "Temporal Dead Zone"
console.log(y); // ❌ Error: Cannot access before initialization
let y = 5;
```

> 📝 **NOTES:**
>
> - Selalu deklarasikan variabel di awal scope
> - `let` dan `const` lebih predictable daripada `var`
> - TDZ (Temporal Dead Zone) adalah area sebelum deklarasi let/const

### 2.5 Closures

```javascript
// Closure = fungsi yang "mengingat" variabel dari scope luarnya

function createCounter() {
  let count = 0; // variabel private

  return {
    increment: function () {
      count++;
      return count;
    },
    decrement: function () {
      count--;
      return count;
    },
    getCount: function () {
      return count;
    },
  };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount()); // 2
console.log(counter.count); // undefined (private!)

// Contoh closure umum: event handler dengan parameter
function createHandler(message) {
  return function () {
    console.log(message);
  };
}

const handler = createHandler("Button clicked!");
button.addEventListener("click", handler);
```

> 📝 **NOTES:**
>
> - Closure adalah fondasi untuk banyak pattern di JS
> - Berguna untuk data privacy dan factory functions
> - Hati-hati memory leak jika closure menyimpan referensi besar

### 2.6 Higher-Order Functions

```javascript
// Higher-Order Function = fungsi yang menerima/mengembalikan fungsi

// Menerima fungsi sebagai parameter
function processArray(arr, callback) {
  const result = [];
  for (let item of arr) {
    result.push(callback(item));
  }
  return result;
}

const numbers = [1, 2, 3];
const doubled = processArray(numbers, (x) => x * 2); // [2, 4, 6]

// Mengembalikan fungsi
function multiply(factor) {
  return function (number) {
    return number * factor;
  };
}

const double = multiply(2);
const triple = multiply(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

// Compose functions
const compose =
  (...fns) =>
  (x) =>
    fns.reduceRight((acc, fn) => fn(acc), x);

const addOne = (x) => x + 1;
const square = (x) => x * x;
const composed = compose(square, addOne); // square(addOne(x))
console.log(composed(2)); // 9
```

---

## 📚 LEVEL 3: DOM & BROWSER APIs

### ⏱️ Estimasi: 3-4 Minggu

### 3.1 DOM Selection

```javascript
// ============ SELECTING ELEMENTS ============

// By ID (returns single element)
const element = document.getElementById("myId");

// By Class (returns HTMLCollection - live)
const elements = document.getElementsByClassName("myClass");

// By Tag (returns HTMLCollection - live)
const divs = document.getElementsByTagName("div");

// Query Selector (returns first match)
const first = document.querySelector(".myClass");
const nested = document.querySelector("#container .item");

// Query Selector All (returns NodeList - static)
const all = document.querySelectorAll(".myClass");

// Traversing DOM
const parent = element.parentElement;
const children = element.children;
const firstChild = element.firstElementChild;
const lastChild = element.lastElementChild;
const next = element.nextElementSibling;
const prev = element.previousElementSibling;
const closest = element.closest(".ancestor"); // cari ancestor
```

> 📝 **NOTES:**
>
> - Gunakan `querySelector` / `querySelectorAll` untuk fleksibilitas
> - HTMLCollection = live (update otomatis), NodeList = static
> - `closest()` sangat berguna untuk event delegation

### 3.2 DOM Manipulation

```javascript
// ============ CREATING ELEMENTS ============
const newDiv = document.createElement("div");
newDiv.id = "newElement";
newDiv.className = "card";
newDiv.textContent = "Hello!";
newDiv.innerHTML = "<strong>Hello!</strong>"; // hati-hati XSS!

// ============ ADDING ELEMENTS ============
parent.appendChild(newDiv); // tambah di akhir
parent.prepend(newDiv); // tambah di awal
parent.insertBefore(newDiv, referenceNode);
element.insertAdjacentHTML("beforeend", "<p>Hi</p>");
// positions: "beforebegin", "afterbegin", "beforeend", "afterend"

// ============ REMOVING ELEMENTS ============
element.remove(); // modern way
parent.removeChild(element); // old way

// ============ MODIFYING ATTRIBUTES ============
element.setAttribute("data-id", "123");
element.getAttribute("data-id");
element.removeAttribute("data-id");
element.hasAttribute("data-id");
element.dataset.id = "123"; // untuk data-* attributes

// ============ MODIFYING CLASSES ============
element.classList.add("active");
element.classList.remove("active");
element.classList.toggle("active");
element.classList.contains("active");
element.classList.replace("old", "new");

// ============ MODIFYING STYLES ============
element.style.color = "red";
element.style.backgroundColor = "blue"; // camelCase!
element.style.cssText = "color: red; background: blue;";

// Get computed styles
const styles = getComputedStyle(element);
console.log(styles.color);
```

> 📝 **NOTES:**
>
> - Hindari `innerHTML` dengan user input (XSS vulnerability!)
> - Gunakan `textContent` untuk text biasa
> - Batch DOM operations untuk performance

### 3.3 Event Handling

```javascript
// ============ ADDING EVENT LISTENERS ============
element.addEventListener("click", function (event) {
  console.log("Clicked!", event);
});

// Arrow function (tidak bisa di-remove)
element.addEventListener("click", (e) => {
  console.log(e.target);
});

// Named function (bisa di-remove)
function handleClick(e) {
  console.log("Clicked!");
}
element.addEventListener("click", handleClick);
element.removeEventListener("click", handleClick);

// ============ EVENT OBJECT ============
element.addEventListener("click", function (e) {
  e.target; // element yang di-click
  e.currentTarget; // element yang listener-nya diattach
  e.type; // "click"
  e.preventDefault(); // mencegah default behavior
  e.stopPropagation(); // stop bubbling
  (e.clientX, e.clientY); // posisi mouse
});

// ============ EVENT DELEGATION ============
// Daripada attach listener ke setiap item:
document.querySelector("#list").addEventListener("click", function (e) {
  if (e.target.matches(".list-item")) {
    console.log("Item clicked:", e.target.textContent);
  }
});

// ============ COMMON EVENTS ============
/*
Mouse: click, dblclick, mouseenter, mouseleave, mousemove
Keyboard: keydown, keyup, keypress
Form: submit, change, input, focus, blur
Window: load, DOMContentLoaded, resize, scroll
Touch: touchstart, touchmove, touchend
*/
```

> 📝 **NOTES:**
>
> - Event Delegation = attach listener ke parent, filter by target
> - Lebih efisien untuk dynamic content
> - `DOMContentLoaded` vs `load`: DOMContentLoaded tidak tunggu images

### 3.4 Event Bubbling & Capturing

```javascript
/*
    Event Flow:
    
    ┌───────────────────────────────────────┐
    │ WINDOW                                │
    │  ┌───────────────────────────────────┐│
    │  │ DOCUMENT                          ││
    │  │  ┌───────────────────────────────┐││
    │  │  │ <html>                        │││
    │  │  │  ┌───────────────────────────┐│││
    │  │  │  │ <body>                    ││││
    │  │  │  │  ┌───────────────────────┐││││
    │  │  │  │  │ <div>                 │││││
    │  │  │  │  │  ┌───────────────────┐│││││
    │  │  │  │  │  │ <button> ← CLICK  ││││││
    │  │  │  │  │  └───────────────────┘│││││
    │  │  │  │  └─────────────────────↑─┘││││  ← BUBBLING (default)
    │  │  │  └───────────────────────↑──┘│││
    │  │  └─────────────────────────↑───┘││
    │  └───────────────────────────↑────┘│
    └─────────────────────────────↑─────┘
              CAPTURING ↓
*/

// Bubbling (default) - dari dalam ke luar
element.addEventListener("click", handler); // useCapture = false

// Capturing - dari luar ke dalam
element.addEventListener("click", handler, true); // useCapture = true

// Stop propagation
element.addEventListener("click", function (e) {
  e.stopPropagation(); // stop bubbling/capturing
});
```

### 3.5 Forms & Validation

```javascript
// ============ FORM HANDLING ============
const form = document.querySelector("#myForm");

form.addEventListener("submit", function (e) {
  e.preventDefault(); // mencegah refresh

  // Mengambil form data
  const formData = new FormData(form);
  const data = Object.fromEntries(formData);

  // Atau satu per satu
  const nama = form.elements["nama"].value;
  const email = document.querySelector("#email").value;

  // Validasi
  if (!validateForm(data)) {
    return;
  }

  // Submit
  submitForm(data);
});

// ============ INPUT EVENTS ============
const input = document.querySelector("#email");

input.addEventListener("input", function (e) {
  console.log("Current value:", e.target.value);
});

input.addEventListener("change", function (e) {
  console.log("Value changed to:", e.target.value);
});

input.addEventListener("focus", function () {
  console.log("Input focused");
});

input.addEventListener("blur", function () {
  console.log("Input blurred");
});

// ============ CUSTOM VALIDATION ============
function validateEmail(email) {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
}

function showError(input, message) {
  const formGroup = input.parentElement;
  formGroup.classList.add("error");
  const errorDiv = formGroup.querySelector(".error-message");
  errorDiv.textContent = message;
}

function clearError(input) {
  const formGroup = input.parentElement;
  formGroup.classList.remove("error");
}
```

### 3.6 Local Storage & Session Storage

```javascript
// ============ LOCAL STORAGE ============
// Data persists even after browser close

// Set item
localStorage.setItem("username", "john");

// Get item
const username = localStorage.getItem("username");

// Remove item
localStorage.removeItem("username");

// Clear all
localStorage.clear();

// Storing objects (must stringify)
const user = { nama: "John", umur: 25 };
localStorage.setItem("user", JSON.stringify(user));
const savedUser = JSON.parse(localStorage.getItem("user"));

// ============ SESSION STORAGE ============
// Data cleared when tab closes
sessionStorage.setItem("key", "value");
sessionStorage.getItem("key");

// ============ PRACTICAL EXAMPLE ============
// Theme preference
function setTheme(theme) {
  document.body.className = theme;
  localStorage.setItem("theme", theme);
}

function loadTheme() {
  const savedTheme = localStorage.getItem("theme") || "light";
  document.body.className = savedTheme;
}

// Cart system
function addToCart(product) {
  let cart = JSON.parse(localStorage.getItem("cart")) || [];
  cart.push(product);
  localStorage.setItem("cart", JSON.stringify(cart));
}
```

> 📝 **NOTES:**
>
> - Storage limit: ~5MB
> - Hanya bisa simpan string (gunakan JSON.stringify/parse)
> - Jangan simpan data sensitif (password, token) di localStorage!

---

## 📚 LEVEL 4: ASYNCHRONOUS JAVASCRIPT

### ⏱️ Estimasi: 3-4 Minggu

### 4.1 Understanding Asynchronous

```javascript
/*
    ┌─────────────────────────────────────────────────────────────┐
    │                    JavaScript Runtime                       │
    ├─────────────────────────────────────────────────────────────┤
    │                                                             │
    │   ┌─────────────┐         ┌─────────────────────────────┐   │
    │   │             │         │                             │   │
    │   │  Call Stack │         │        Web APIs             │   │
    │   │             │         │   (setTimeout, fetch, DOM)  │   │
    │   │             │         │                             │   │
    │   └──────┬──────┘         └──────────────┬──────────────┘   │
    │          │                               │                  │
    │          │                               ▼                  │
    │          │                    ┌──────────────────────┐      │
    │          │                    │    Callback Queue    │      │
    │          │                    │  (Task Queue)        │      │
    │          │                    └──────────┬───────────┘      │
    │          │                               │                  │
    │          │         ┌─────────────────────┘                  │
    │          │         │                                        │
    │          ▼         ▼                                        │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │                    Event Loop                       │   │
    │   │   (checks if call stack is empty, then moves       │   │
    │   │    callbacks from queue to stack)                   │   │
    │   └─────────────────────────────────────────────────────┘   │
    └─────────────────────────────────────────────────────────────┘
*/

// Synchronous - blocking
console.log("1");
console.log("2");
console.log("3");
// Output: 1, 2, 3

// Asynchronous - non-blocking
console.log("1");
setTimeout(() => console.log("2"), 0); // tetap async meski 0ms!
console.log("3");
// Output: 1, 3, 2
```

### 4.2 Callbacks

```javascript
// Callback = fungsi yang dipassing ke fungsi lain

// Simple callback
function greet(name, callback) {
  console.log("Hello, " + name);
  callback();
}

greet("John", function () {
  console.log("Callback executed!");
});

// Async callback
function fetchData(callback) {
  setTimeout(() => {
    const data = { id: 1, name: "Product" };
    callback(null, data); // convention: error first
  }, 1000);
}

fetchData((error, data) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(data);
});

// ❌ CALLBACK HELL - hindari ini!
getData(function (a) {
  getMoreData(a, function (b) {
    getEvenMoreData(b, function (c) {
      getYetMoreData(c, function (d) {
        // 😱 Pyramid of doom!
      });
    });
  });
});
```

> 📝 **NOTES:**
>
> - Callback adalah cara lama handle async
> - Callback hell = nested callbacks yang susah dibaca
> - Solusi: Promises dan async/await

### 4.3 Promises

```javascript
// ============ CREATING PROMISES ============
const myPromise = new Promise((resolve, reject) => {
  // async operation
  const success = true;

  if (success) {
    resolve("Data berhasil diambil!");
  } else {
    reject(new Error("Gagal mengambil data"));
  }
});

// ============ CONSUMING PROMISES ============
myPromise
  .then((result) => {
    console.log(result);
    return "Next step";
  })
  .then((nextResult) => {
    console.log(nextResult);
  })
  .catch((error) => {
    console.error(error);
  })
  .finally(() => {
    console.log("Selesai (sukses atau gagal)");
  });

// ============ PROMISE STATES ============
/*
    Pending   → operasi belum selesai
    Fulfilled → resolve() dipanggil
    Rejected  → reject() dipanggil
*/

// ============ PROMISE METHODS ============

// Promise.all - tunggu semua selesai (fail jika ada yang fail)
const promises = [
  fetch("/api/users"),
  fetch("/api/products"),
  fetch("/api/orders"),
];

Promise.all(promises)
  .then(([users, products, orders]) => {
    console.log("All data loaded!");
  })
  .catch((error) => {
    console.log("At least one failed:", error);
  });

// Promise.allSettled - tunggu semua selesai (tidak fail)
Promise.allSettled(promises).then((results) => {
  results.forEach((result) => {
    if (result.status === "fulfilled") {
      console.log(result.value);
    } else {
      console.log(result.reason);
    }
  });
});

// Promise.race - ambil yang pertama selesai
Promise.race(promises).then((firstResult) => {
  console.log("First to finish:", firstResult);
});

// Promise.any - ambil yang pertama sukses
Promise.any(promises).then((firstSuccess) => {
  console.log("First success:", firstSuccess);
});
```

### 4.4 Async/Await

```javascript
// ============ BASIC ASYNC/AWAIT ============
async function fetchUserData() {
  try {
    const response = await fetch("/api/users");
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Error:", error);
    throw error;
  }
}

// Memanggil async function
fetchUserData()
  .then((data) => console.log(data))
  .catch((error) => console.error(error));

// Atau dengan async wrapper
async function main() {
  const data = await fetchUserData();
  console.log(data);
}
main();

// ============ PARALLEL EXECUTION ============
// ❌ Sequential (lambat)
async function sequential() {
  const user = await fetchUser(); // tunggu selesai
  const posts = await fetchPosts(); // baru mulai
  const comments = await fetchComments(); // baru mulai
}

// ✅ Parallel (cepat)
async function parallel() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchComments(),
  ]);
}

// ============ ERROR HANDLING ============
async function robustFetch() {
  try {
    const response = await fetch("/api/data");

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    return data;
  } catch (error) {
    if (error instanceof TypeError) {
      console.error("Network error");
    } else {
      console.error("Error:", error.message);
    }
    throw error;
  } finally {
    console.log("Request completed");
  }
}
```

> 📝 **NOTES:**
>
> - async function SELALU return Promise
> - await HANYA bisa digunakan di dalam async function
> - Selalu gunakan try-catch untuk error handling
> - Gunakan Promise.all() untuk parallel execution

### 4.5 Fetch API

```javascript
// ============ BASIC FETCH ============
fetch("https://api.example.com/data")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));

// ============ FETCH WITH ASYNC/AWAIT ============
async function fetchData() {
  const response = await fetch("https://api.example.com/data");
  const data = await response.json();
  return data;
}

// ============ HTTP METHODS ============

// GET (default)
fetch("/api/users");

// POST
fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "John",
    email: "john@example.com",
  }),
});

// PUT
fetch("/api/users/1", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "John Updated",
  }),
});

// DELETE
fetch("/api/users/1", {
  method: "DELETE",
});

// ============ COMPLETE EXAMPLE ============
class ApiService {
  constructor(baseURL) {
    this.baseURL = baseURL;
  }

  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;

    const defaultHeaders = {
      "Content-Type": "application/json",
    };

    const config = {
      ...options,
      headers: {
        ...defaultHeaders,
        ...options.headers,
      },
    };

    if (config.body) {
      config.body = JSON.stringify(config.body);
    }

    try {
      const response = await fetch(url, config);

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      console.error("API Error:", error);
      throw error;
    }
  }

  get(endpoint) {
    return this.request(endpoint);
  }

  post(endpoint, data) {
    return this.request(endpoint, { method: "POST", body: data });
  }

  put(endpoint, data) {
    return this.request(endpoint, { method: "PUT", body: data });
  }

  delete(endpoint) {
    return this.request(endpoint, { method: "DELETE" });
  }
}

// Usage
const api = new ApiService("https://api.example.com");
const users = await api.get("/users");
await api.post("/users", { name: "John" });
```

### 4.6 Error Handling Best Practices

```javascript
// ============ CUSTOM ERROR CLASSES ============
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

class NetworkError extends Error {
  constructor(message, status) {
    super(message);
    this.name = "NetworkError";
    this.status = status;
  }
}

// ============ CENTRALIZED ERROR HANDLING ============
async function fetchWithErrorHandling(url) {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      switch (response.status) {
        case 400:
          throw new ValidationError("Invalid request");
        case 401:
          throw new Error("Unauthorized");
        case 404:
          throw new Error("Resource not found");
        case 500:
          throw new NetworkError("Server error", 500);
        default:
          throw new NetworkError(
            `HTTP Error: ${response.status}`,
            response.status,
          );
      }
    }

    return await response.json();
  } catch (error) {
    if (error instanceof TypeError) {
      throw new NetworkError("Network connection failed", 0);
    }
    throw error;
  }
}

// ============ GLOBAL ERROR HANDLER ============
window.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled promise rejection:", event.reason);
  // Send to error tracking service
});

window.addEventListener("error", (event) => {
  console.error("Global error:", event.error);
});
```

---

## 📚 LEVEL 5: ADVANCED CONCEPTS

### ⏱️ Estimasi: 4-6 Minggu

### 5.1 Object-Oriented Programming (OOP)

```javascript
// ============ ES6 CLASSES ============
class Animal {
  // Constructor
  constructor(name) {
    this.name = name;
  }

  // Instance method
  speak() {
    console.log(`${this.name} makes a sound`);
  }

  // Getter
  get info() {
    return `Animal: ${this.name}`;
  }

  // Setter
  set nickname(value) {
    this._nickname = value;
  }

  // Static method
  static isAnimal(obj) {
    return obj instanceof Animal;
  }
}

// Inheritance
class Dog extends Animal {
  constructor(name, breed) {
    super(name); // panggil parent constructor
    this.breed = breed;
  }

  speak() {
    console.log(`${this.name} barks`);
  }

  fetch() {
    console.log(`${this.name} fetches the ball`);
  }
}

const dog = new Dog("Buddy", "Golden Retriever");
dog.speak(); // "Buddy barks"
Dog.isAnimal(dog); // true (inherited static method)

// ============ PRIVATE FIELDS (ES2022) ============
class BankAccount {
  #balance = 0; // private field

  constructor(initialBalance) {
    this.#balance = initialBalance;
  }

  deposit(amount) {
    if (amount > 0) {
      this.#balance += amount;
    }
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount(1000);
account.deposit(500);
console.log(account.getBalance()); // 1500
console.log(account.#balance); // SyntaxError: Private field
```

### 5.2 Prototypes & Inheritance

```javascript
// ============ PROTOTYPE CHAIN ============
/*
    dog → Dog.prototype → Animal.prototype → Object.prototype → null
*/

function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function () {
  console.log(`${this.name} makes a sound`);
};

function Dog(name, breed) {
  Animal.call(this, name); // call parent constructor
  this.breed = breed;
}

// Set up prototype chain
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function () {
  console.log(`${this.name} barks`);
};

// ============ CHECKING PROTOTYPES ============
const dog = new Dog("Buddy", "Golden");

dog instanceof Dog; // true
dog instanceof Animal; // true
dog instanceof Object; // true

Dog.prototype.isPrototypeOf(dog); // true
Animal.prototype.isPrototypeOf(dog); // true

Object.getPrototypeOf(dog) === Dog.prototype; // true
```

> 📝 **NOTES:**
>
> - Semua object di JS punya prototype
> - Class di ES6 adalah "syntactic sugar" untuk prototype
> - Pahami prototype untuk debugging dan performance

### 5.3 this Keyword

```javascript
// ============ RULES OF 'this' ============

// 1. Global Context
console.log(this); // window (browser) / global (Node.js)

// 2. Object Method
const obj = {
  name: "John",
  greet() {
    console.log(this.name); // "John"
  },
};
obj.greet();

// 3. Constructor / Class
class Person {
  constructor(name) {
    this.name = name; // instance
  }
}

// 4. Explicit Binding (call, apply, bind)
function greet() {
  console.log(this.name);
}

const user = { name: "John" };
greet.call(user); // "John"
greet.apply(user); // "John"

const boundGreet = greet.bind(user);
boundGreet(); // "John"

// 5. Arrow Functions - NO OWN 'this'
const obj2 = {
  name: "John",
  greet: () => {
    console.log(this.name); // undefined (inherits from outer scope)
  },
  greetCorrect() {
    const inner = () => {
      console.log(this.name); // "John" (inherits from greetCorrect)
    };
    inner();
  },
};

// ============ COMMON PITFALLS ============

// Problem: losing 'this' in callback
class Counter {
  constructor() {
    this.count = 0;
  }

  // ❌ This will fail
  startBad() {
    setInterval(function () {
      this.count++; // 'this' is window, not Counter!
    }, 1000);
  }

  // ✅ Solution 1: Arrow function
  startGood1() {
    setInterval(() => {
      this.count++; // 'this' is Counter
    }, 1000);
  }

  // ✅ Solution 2: bind
  startGood2() {
    setInterval(
      function () {
        this.count++;
      }.bind(this),
      1000,
    );
  }

  // ✅ Solution 3: save reference
  startGood3() {
    const self = this;
    setInterval(function () {
      self.count++;
    }, 1000);
  }
}
```

### 5.4 Modules

```javascript
// ============ ES6 MODULES ============

// math.js - Named exports
export const PI = 3.14159;
export function add(a, b) {
    return a + b;
}
export function multiply(a, b) {
    return a * b;
}

// utils.js - Default export
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// user.js - Mixed exports
export const DEFAULT_ROLE = "user";
export class User {
    constructor(name) {
        this.name = name;
    }
}
export default User;

// ============ IMPORTING ============

// main.js
import formatDate from './utils.js';              // default
import { PI, add, multiply } from './math.js';    // named
import * as math from './math.js';                // namespace
import User, { DEFAULT_ROLE } from './user.js';   // mixed
import { add as addition } from './math.js';      // alias

// ============ DYNAMIC IMPORTS ============
async function loadModule() {
    const module = await import('./heavy-module.js');
    module.heavyFunction();
}

// Conditional import
if (condition) {
    const { feature } = await import('./feature.js');
    feature();
}

// ============ HTML SCRIPT TAG ============
// <script type="module" src="main.js"></script>
```

> 📝 **NOTES:**
>
> - Gunakan `type="module"` di script tag
> - Modules are deferred by default
> - Each module has its own scope

### 5.5 Regular Expressions

```javascript
// ============ CREATING REGEX ============
const regex1 = /pattern/flags;
const regex2 = new RegExp("pattern", "flags");

// ============ FLAGS ============
// g - global (find all matches)
// i - case insensitive
// m - multiline
// s - dotall (. matches newline)
// u - unicode

// ============ COMMON PATTERNS ============
const patterns = {
    email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    phone: /^\+?[\d\s-]{10,}$/,
    url: /^https?:\/\/[\w.-]+(?:\/[\w.-]*)*$/,
    username: /^[a-zA-Z0-9_]{3,20}$/,
    password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d]{8,}$/,
    htmlTag: /<[^>]+>/g,
    whitespace: /\s+/g,
    numbers: /\d+/g
};

// ============ METHODS ============
const str = "Hello World";

// test - returns boolean
/World/.test(str);  // true

// match - returns array of matches
str.match(/o/g);    // ["o", "o"]

// matchAll - returns iterator
[...str.matchAll(/o/g)];

// replace
str.replace(/World/, "JavaScript");  // "Hello JavaScript"

// split
"a,b,c".split(/,/);  // ["a", "b", "c"]

// search - returns index
str.search(/World/);  // 6

// ============ PRACTICAL EXAMPLES ============

// Validate email
function isValidEmail(email) {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// Extract numbers from string
function extractNumbers(str) {
    return str.match(/\d+/g)?.map(Number) || [];
}

// Slugify
function slugify(text) {
    return text
        .toLowerCase()
        .replace(/[^\w\s-]/g, '')
        .replace(/\s+/g, '-')
        .replace(/-+/g, '-')
        .trim();
}

// Mask credit card
function maskCreditCard(number) {
    return number.replace(/\d(?=\d{4})/g, '*');
}
```

### 5.6 Functional Programming Concepts

```javascript
// ============ PURE FUNCTIONS ============
// Same input → same output, no side effects

// ❌ Impure
let count = 0;
function impureIncrement() {
  count++;
  return count;
}

// ✅ Pure
function pureIncrement(count) {
  return count + 1;
}

// ============ IMMUTABILITY ============

// ❌ Mutating
function addItemBad(arr, item) {
  arr.push(item);
  return arr;
}

// ✅ Immutable
function addItemGood(arr, item) {
  return [...arr, item];
}

// Object immutability
const user = { name: "John", age: 25 };
const updatedUser = { ...user, age: 26 };

// ============ HIGHER-ORDER FUNCTIONS ============

// Function composition
const compose =
  (...fns) =>
  (x) =>
    fns.reduceRight((acc, fn) => fn(acc), x);

const pipe =
  (...fns) =>
  (x) =>
    fns.reduce((acc, fn) => fn(acc), x);

// Example
const addTax = (price) => price * 1.1;
const applyDiscount = (price) => price * 0.9;
const formatPrice = (price) => `$${price.toFixed(2)}`;

const calculateFinalPrice = pipe(addTax, applyDiscount, formatPrice);

calculateFinalPrice(100); // "$99.00"

// ============ CURRYING ============
// Transform function with multiple args into sequence of functions

const add = (a) => (b) => (c) => a + b + c;
add(1)(2)(3); // 6

// Practical currying
const multiply = (a) => (b) => a * b;
const double = multiply(2);
const triple = multiply(3);

double(5); // 10
triple(5); // 15

// ============ PARTIAL APPLICATION ============
const greet = (greeting, name) => `${greeting}, ${name}!`;
const sayHello = greet.bind(null, "Hello");
sayHello("John"); // "Hello, John!"

// ============ MEMOIZATION ============
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalculation = memoize((n) => {
  console.log("Calculating...");
  return n * 2;
});

expensiveCalculation(5); // Calculating... 10
expensiveCalculation(5); // 10 (cached, no log)
```

---

## 📚 LEVEL 6: MODERN JS & TOOLS

### ⏱️ Estimasi: 3-4 Minggu

### 6.1 ES6+ Features Summary

```javascript
// ============ ES6 (2015) ============
let, const                    // Block-scoped variables
Arrow functions              // () => {}
Template literals            // `Hello ${name}`
Destructuring               // const { a, b } = obj
Spread/Rest operators       // ...arr, ...obj
Default parameters          // function(a = 1)
Classes                     // class Foo extends Bar
Modules                     // import/export
Promises                    // Promise, .then(), .catch()
Symbol                      // Symbol("description")
for...of                    // Iterate over iterables
Map, Set                    // New data structures

// ============ ES7 (2016) ============
Array.includes()            // [1,2,3].includes(2)
Exponentiation operator     // 2 ** 3 = 8

// ============ ES8 (2017) ============
async/await                 // Async functions
Object.values/entries       // Object.values(obj)
String padding              // "5".padStart(3, "0")

// ============ ES9 (2018) ============
Rest/Spread for objects     // { ...obj }
Promise.finally()           // .finally(() => {})
Async iteration             // for await...of

// ============ ES10 (2019) ============
Array.flat/flatMap          // [[1,2],[3,4]].flat()
Object.fromEntries          // Object.fromEntries([["a", 1]])
Optional catch binding      // catch { } (no parameter)

// ============ ES11 (2020) ============
Optional chaining           // obj?.prop?.method?.()
Nullish coalescing          // value ?? "default"
Promise.allSettled          // Wait for all, success or fail
BigInt                      // 9007199254740991n
globalThis                  // Unified global object

// ============ ES12 (2021) ============
Logical assignment          // a ||= b, a &&= b, a ??= b
String.replaceAll           // "foo".replaceAll("o", "a")
Numeric separators          // 1_000_000
Promise.any                 // First to succeed

// ============ ES13 (2022) ============
Top-level await             // await outside async function
.at() method                // arr.at(-1) = last element
Object.hasOwn               // Object.hasOwn(obj, "prop")
Class fields                // class { field = value; #private = value; }
```

### 6.2 JavaScript Design Patterns

```javascript
// ============ SINGLETON ============
const Singleton = (function () {
  let instance;

  function createInstance() {
    return { name: "I am the singleton" };
  }

  return {
    getInstance: function () {
      if (!instance) {
        instance = createInstance();
      }
      return instance;
    },
  };
})();

// ============ FACTORY ============
class UserFactory {
  createUser(type) {
    switch (type) {
      case "admin":
        return new Admin();
      case "member":
        return new Member();
      default:
        return new Guest();
    }
  }
}

// ============ OBSERVER ============
class EventEmitter {
  constructor() {
    this.events = {};
  }

  on(event, listener) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(listener);
  }

  emit(event, data) {
    if (this.events[event]) {
      this.events[event].forEach((listener) => listener(data));
    }
  }

  off(event, listener) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter((l) => l !== listener);
    }
  }
}

// ============ MODULE ============
const ShoppingCart = (function () {
  // Private
  let items = [];

  // Public
  return {
    addItem(item) {
      items.push(item);
    },
    getItems() {
      return [...items];
    },
    getTotal() {
      return items.reduce((sum, item) => sum + item.price, 0);
    },
  };
})();

// ============ DECORATOR ============
function withTimestamp(fn) {
  return function (...args) {
    console.log(`Called at: ${new Date().toISOString()}`);
    return fn.apply(this, args);
  };
}

const logMessage = withTimestamp((msg) => console.log(msg));
logMessage("Hello!"); // Logs timestamp then "Hello!"
```

### 6.3 Build Tools & Package Managers

```bash
# ============ NPM (Node Package Manager) ============
npm init -y                    # Initialize project
npm install lodash            # Install dependency
npm install -D webpack        # Install dev dependency
npm install -g typescript     # Install globally
npm update                    # Update packages
npm run build                 # Run script from package.json
npm audit                     # Check security vulnerabilities

# ============ PACKAGE.JSON ============
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "build": "webpack --mode production",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "webpack": "^5.0.0"
  }
}

# ============ BUILD TOOLS ============
# Webpack - Module bundler
# Vite - Next generation build tool (recommended!)
# Parcel - Zero config bundler
# Rollup - ES modules bundler

# Quick start with Vite
npm create vite@latest my-project
cd my-project
npm install
npm run dev
```

### 6.4 Testing Basics

```javascript
// ============ JEST TESTING ============

// math.js
function add(a, b) {
  return a + b;
}
module.exports = { add };

// math.test.js
const { add } = require("./math");

describe("Math functions", () => {
  test("adds 1 + 2 to equal 3", () => {
    expect(add(1, 2)).toBe(3);
  });

  test("adds negative numbers", () => {
    expect(add(-1, -2)).toBe(-3);
  });
});

// ============ COMMON MATCHERS ============
expect(value).toBe(expected); // Exact equality
expect(value).toEqual(expected); // Deep equality
expect(value).toBeTruthy(); // Truthy check
expect(value).toBeFalsy(); // Falsy check
expect(value).toBeNull(); // Null check
expect(value).toBeUndefined(); // Undefined check
expect(value).toContain(item); // Array contains
expect(fn).toThrow(); // Function throws

// ============ ASYNC TESTING ============
test("async data fetching", async () => {
  const data = await fetchData();
  expect(data.name).toBe("John");
});

// ============ MOCK FUNCTIONS ============
const mockFn = jest.fn();
mockFn.mockReturnValue(42);
expect(mockFn()).toBe(42);
expect(mockFn).toHaveBeenCalled();
```

### 6.5 Debugging Techniques

```javascript
// ============ CONSOLE METHODS ============
console.log("Basic log");
console.error("Error message");
console.warn("Warning message");
console.info("Info message");

console.table([
  { name: "John", age: 25 },
  { name: "Jane", age: 30 },
]);
console.group("Group Name");
console.log("Inside group");
console.groupEnd();

console.time("Timer");
// ... code to measure
console.timeEnd("Timer");

console.count("Counter"); // Counts how many times called
console.trace(); // Stack trace

// ============ DEBUGGER STATEMENT ============
function complexFunction(data) {
  debugger; // Breakpoint - buka DevTools, akan pause di sini
  return processData(data);
}

// ============ BROWSER DEVTOOLS ============
/*
F12 - Open DevTools
Ctrl+Shift+I - Open DevTools (alternative)

Tabs:
- Elements: Inspect DOM
- Console: JavaScript console
- Sources: Debugging, breakpoints
- Network: Network requests
- Performance: Performance profiling
- Memory: Memory analysis
*/

// ============ COMMON DEBUGGING PATTERNS ============

// Log object state
console.log("User state:", JSON.parse(JSON.stringify(user)));

// Conditional breakpoint (di DevTools)
// Right-click line number → Add conditional breakpoint

// Monitor function calls
function monitorFunction(fn, name) {
  return function (...args) {
    console.log(`${name} called with:`, args);
    const result = fn.apply(this, args);
    console.log(`${name} returned:`, result);
    return result;
  };
}
```

---

## 📚 LEVEL 7: PROJECTS & SPECIALIZATION

### ⏱️ Ongoing

### 7.1 Project Ideas (Progression)

```
┌─────────────────────────────────────────────────────────────────────┐
│                      PROJECT PROGRESSION                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEGINNER PROJECTS:                                                │
│  □ Calculator App                                                  │
│  □ Todo List dengan LocalStorage                                   │
│  □ Digital Clock dengan multiple timezones                         │
│  □ Quiz App                                                        │
│  □ Random Quote Generator (Fetch API)                              │
│                                                                     │
│  INTERMEDIATE PROJECTS:                                            │
│  □ Weather App dengan API                                          │
│  □ Movie Database (TMDB API)                                       │
│  □ E-commerce Cart System                                          │
│  □ Note-taking App dengan CRUD                                     │
│  □ Expense Tracker                                                 │
│  □ Pomodoro Timer                                                  │
│                                                                     │
│  ADVANCED PROJECTS:                                                │
│  □ Real-time Chat Application                                      │
│  □ Kanban Board (Drag & Drop)                                      │
│  □ Social Media Dashboard                                          │
│  □ Collaborative Text Editor                                       │
│  □ Video Streaming Platform                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 7.2 Specialization Paths

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SPECIALIZATION PATHS                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  🌐 FRONTEND DEVELOPMENT                                           │
│     → React.js / Vue.js / Angular                                  │
│     → State Management (Redux, Zustand, Pinia)                     │
│     → CSS Frameworks (Tailwind, Bootstrap)                         │
│     → Testing (Jest, Cypress, Testing Library)                     │
│                                                                     │
│  ⚙️ BACKEND DEVELOPMENT                                            │
│     → Node.js & Express                                            │
│     → Database (MongoDB, PostgreSQL)                               │
│     → Authentication (JWT, OAuth)                                  │
│     → GraphQL                                                      │
│                                                                     │
│  📱 MOBILE DEVELOPMENT                                             │
│     → React Native                                                 │
│     → Ionic                                                        │
│     → PWA (Progressive Web Apps)                                   │
│                                                                     │
│  🖥️ FULL-STACK DEVELOPMENT                                        │
│     → Next.js / Nuxt.js                                           │
│     → MERN/MEAN Stack                                             │
│     → Deployment (Vercel, Netlify, AWS)                           │
│                                                                     │
│  🎮 SPECIALIZED AREAS                                              │
│     → Game Development (Phaser, Three.js)                         │
│     → Desktop Apps (Electron)                                      │
│     → Data Visualization (D3.js)                                   │
│     → Machine Learning (TensorFlow.js)                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📋 LEARNING RESOURCES

### Free Resources

```
📚 DOCUMENTATION:
   • MDN Web Docs (developer.mozilla.org) - THE BIBLE
   • JavaScript.info - Modern JS tutorial

🎥 VIDEO COURSES:
   • freeCodeCamp YouTube
   • Traversy Media
   • The Net Ninja
   • Fireship

🎮 INTERACTIVE:
   • freeCodeCamp.org
   • Codecademy JavaScript
   • JavaScript30 by Wes Bos

📝 PRACTICE:
   • LeetCode
   • Codewars
   • HackerRank
   • Exercism
```

### Paid Resources (Worth It!)

```
💰 COURSES:
   • Udemy - Jonas Schmedtmann's courses
   • Frontend Masters
   • Egghead.io
   • Pluralsight

📖 BOOKS:
   • "Eloquent JavaScript" (free online too!)
   • "You Don't Know JS" series
   • "JavaScript: The Good Parts"
```

---

## ✅ FINAL CHECKLIST

```
□ Level 1: Variables, Types, Operators, Loops, Functions
□ Level 2: Array Methods, Objects, Scope, Closures
□ Level 3: DOM, Events, Forms, Storage
□ Level 4: Promises, Async/Await, Fetch
□ Level 5: OOP, Prototypes, This, Modules, Regex, FP
□ Level 6: ES6+, Patterns, Build Tools, Testing
□ Level 7: Projects & Specialization
```

---

> 💡 **TIPS SUKSES:**
>
> 1. **Code every day** - Konsistensi > Intensitas
> 2. **Build projects** - Teori tanpa praktek = lupa
> 3. **Read other's code** - GitHub, open source
> 4. **Teach what you learn** - Blog, video, atau bantu di forum
> 5. **Don't tutorial hell** - Setelah belajar, langsung build!
> 6. **Embrace errors** - Error adalah guru terbaik
> 7. **Join community** - Discord, Reddit, Twitter dev community

**Selamat belajar! 🚀**
