# Marquee Training — Day 1: DSA + MERN Foundations

---

## Part A — DSA (Java)

### 1. How Java Code Becomes Machine-Readable

Computers only understand **binary** — a long stream of `0`s and `1`s. Java sits at a much higher level of abstraction, which makes it readable for humans. Here's the full journey your code takes:

```
YourCode.java  →  [javac compiler]  →  YourCode.class (bytecode)  →  [JVM]  →  Machine instructions
```

1. **You write** `.java` source code (human-readable).
2. **`javac`** compiles it into **bytecode** (`.class` file) — a middle format that no specific machine understands natively.
3. **The JVM (Java Virtual Machine)** reads the bytecode and translates it into native machine instructions for whatever OS/hardware you're running on.

> **Why this matters for interviews:** This is why Java is called "platform-independent" — the same `.class` file runs on Windows, Mac, Linux, as long as a JVM is installed. The phrase to remember: *"Write once, run anywhere."*

**Real-world analogy:** Think of bytecode like a universal recipe written in French. The JVM is a translator who reads the French recipe and cooks it using whatever kitchen tools (hardware) are available locally.

---

### 2. Programs, Variables, and Data Types

#### What is a Program?
A **program** is a sequence of instructions that tells a computer how to solve a specific problem.

> **Real-world analogy:** A cooking recipe is a program. Each step ("add 2 eggs", "stir for 3 minutes") is an instruction. The chef (CPU) follows it to produce the final dish (output).

#### What is a Variable?
A **variable** is a named container in memory that holds a value — and that value can change while the program runs.

```java
int age = 20;       // 'age' holds the value 20
age = 21;           // now it holds 21 — the variable changed
String name = "Shuichi";
```

> **Real-world analogy:** Think of a variable like a labelled box. The label is the name (`age`), the box is the memory space, and whatever's inside is the value.

#### Data Types in Java

Java is **strongly typed** — every variable must have a declared type.

**Primitive types** (hold the actual value directly in memory):

| Type | Size | Range | Example Use |
|---|---|---|---|
| `byte` | 1 byte | -128 to 127 | Small counters, file data |
| `short` | 2 bytes | -32,768 to 32,767 | Rarely used |
| `int` | 4 bytes | ~-2.1B to 2.1B | Most common integer use |
| `long` | 8 bytes | ~-9.2 × 10¹⁸ to 9.2 × 10¹⁸ | Large IDs, timestamps |
| `float` | 4 bytes | ~7 decimal digits | Basic decimals |
| `double` | 8 bytes | ~15 decimal digits | Scientific calculations |
| `char` | 2 bytes | Single Unicode character | Letters, symbols |
| `boolean` | 1 bit (effective) | `true` or `false` | Flags, conditions |

**Non-primitive (Reference) types** (hold a *reference/address* to where the data lives in memory):

- `String` — sequence of characters
- `Arrays` — collection of same-type elements
- `Classes` and `Objects` — your own custom types

> **Real-world analogy for reference types:** A primitive is like having cash in your wallet. A reference type is like having a debit card — the card itself isn't the money, it's a pointer to where the money is stored (the bank account).

```java
int x = 5;           // primitive — x IS the value 5
String s = "hello";  // reference — s points to a String object in memory
```

---

### 3. Bits, Bytes, and Size Thinking

| Unit | Size |
|---|---|
| 1 bit | A single `0` or `1` |
| 1 byte | 8 bits |
| 1 KB | 1,024 bytes |
| 1 MB | 1,024 KB |
| 1 GB | 1,024 MB |

**Why this matters for DSA:**  
When you store a million `int` values in an array, you're using `1,000,000 × 4 bytes = 4 MB`. In competitive programming or system design, memory constraints (like "use less than 256 MB") make this critical.

> **Real-world example:** A 4K video frame is roughly 8 MB of raw data. A game storing 1 million enemy positions (as ints) uses only ~4 MB. Understanding this helps you choose the right data type.

---

### 4. Big Number Sense — Powers of 2

This is a mental math shortcut that's extremely useful in DSA.

```
2^10  ≈  10^3  (1,024 ≈ 1,000)
2^20  ≈  10^6  (about 1 million)
2^30  ≈  10^9  (about 1 billion)
2^32  ≈  4 × 10^9  (because 2^32 = 4 × 2^30)
```

**Why this matters:**
- `int` in Java is 32 bits → max value ≈ 2.1 × 10⁹ (signed, so half of 4 × 10⁹)
- If your answer can exceed ~2 billion, switch to `long`
- Time complexity of O(N²) with N = 10⁵ → 10¹⁰ operations → **too slow**, needs optimization

> **Interview tip:** When you see a constraint like "N ≤ 10⁵", immediately think about what O(N²) looks like vs O(N log N). This mental model helps you decide your algorithm before writing a single line.

---

### 5. Hello World — First Java Program

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

Breaking it down:

| Part | Meaning |
|---|---|
| `public class Main` | Defines a class named `Main`. Every Java program lives inside a class. |
| `public static void main(String[] args)` | The entry point — JVM calls this method to start your program. |
| `System.out.println(...)` | Prints text to the console followed by a newline. |

---

### 6. What to Prepare for Next DSA Class

Be ready to answer verbally:
- What is a program?
- What is a variable?
- What are data types? Primitive vs non-primitive?
- What are bits and bytes?
- What is the approximate size of `int`, `long`, `double`?

---

## Part B — MERN (Web Fundamentals)

### 1. Client–Server Architecture

When you open Instagram on your phone, a lot happens before you see your feed:

```
[Your Phone / Browser]  →  Request  →  [Server]
                                            ↓
                                   1. Auth check (are you logged in?)
                                   2. Authorization (are you allowed to see this?)
                                   3. Business logic (fetch relevant posts)
                                   4. Database query (get data)
                                            ↓
[Your Phone / Browser]  ←  Response  ←  [Server]
```

It's **not** just request → response. There are multiple steps on the server side before data comes back.

> **Real-world example:** Ordering at a restaurant. You (client) give your order to the waiter (server). The waiter checks if you're seated (auth), checks if the item is on the menu (business logic), goes to the kitchen (database), and brings back the food (response).

---

### 2. IP Address and Domain Name

- **IP address** — the actual numerical address of a server on the internet. e.g., `142.250.195.46`
- **Domain name** — a human-readable alias. e.g., `google.com`

Humans are bad at remembering long numbers. Imagine having to type `142.250.195.46` every time you wanted to Google something. Domain names solve that problem.

> **Real-world analogy:** An IP address is like a GPS coordinate (precise but hard to remember). A domain name is like a landmark name — "Go to the Eiffel Tower" instead of "Go to 48.8584° N, 2.2945° E".

---

### 3. DNS — Domain Name System

DNS is essentially the **phonebook of the internet**. When you type `google.com`:

```
You type: google.com
     ↓
DNS Resolver (usually your ISP or 8.8.8.8)
     ↓
Finds: google.com = 142.250.195.46
     ↓
Your browser connects to that IP
```

> **Why it matters:** If a company moves their servers, they just update the DNS record. Your bookmark (`google.com`) still works — you never need to know the new IP changed.

---

### 4. Why MERN Stack? (React + Node)

The MERN stack is:

| Letter | Technology | Role |
|---|---|---|
| M | MongoDB | Database |
| E | Express.js | Backend framework (runs on Node) |
| R | React | Frontend UI |
| N | Node.js | Backend runtime (runs JS on server) |

**The key advantage:** both the frontend (React) and backend (Node/Express) are written in **JavaScript**. You only need to master one language deeply rather than splitting your brain between Python/Java for backend and JS for frontend.

**Learning path:**
```
HTML → CSS → JavaScript → React (frontend) → Node.js + Express (backend) → MongoDB (database)
```

> **Real-world analogy:** MERN is like a restaurant where everyone speaks the same language. The waiter, cook, and manager all speak JavaScript — communication is seamless. Other stacks (Java backend + React frontend) are like a restaurant where the kitchen staff speak a different language — functional, but slower.

---

## Placement / Industry Context

### Company Types

| Type | Focus | What They Want |
|---|---|---|
| **Product-based** (Google, Amazon, Flipkart) | Scale, engineering quality | Strong DSA + system design |
| **Service-based** (TCS, Infosys, Wipro) | Client delivery | Practical skills, adaptability |
| **Startups** | Speed, ownership | Projects, full-stack skills, initiative |

### Why DSA Is a Long-Term Investment

Tech stacks are **temporary**. The framework trendy today (React) might be replaced in 10 years. But **problem-solving fundamentals don't expire**.

Two types of engineers in the industry:
1. **Builders** — use tools and frameworks to ship products fast
2. **Optimizers** — write code that runs faster, uses less memory, scales better (saves companies real money)

Both need DSA. But optimizers need it at a deeper level.

> **Real-world example:** When WhatsApp scaled to 900 million users with only 50 engineers, it was because their engineers wrote extremely efficient code — not because they used the "right" framework.

---

## Assignment (MERN)

**Task:** Build a static website using HTML + CSS within 1 week.

**Rule:** Don't use AI to generate the full code. Use it only to understand concepts.

### Static vs Dynamic Website

| | Static | Dynamic |
|---|---|---|
| **Content** | Fixed for all users | Changes per user/request |
| **Tech** | HTML, CSS, basic JS | Backend + database + frontend |
| **Example** | A portfolio site | Instagram, Amazon, Netflix |
| **Hosting** | Simple (GitHub Pages) | Needs a server |

> **Real-world analogy:** A static site is like a printed brochure — everyone gets the same content. A dynamic site is like a customized newspaper that shows you different articles based on your preferences and history.

---

## Self-Study Routine

| Block | Duration | Focus |
|---|---|---|
| DSA | 4 hours/day | Problem solving, algorithms, data structures in Java |
| MERN | 2 hours/day | HTML, CSS, then JS, then React |

**Consistency beats intensity.** 6 focused hours every day compounds much faster than occasional 12-hour cramming sessions.

---

## Quick Revision Cheatsheet

```
Java Flow:    .java → bytecode (.class) → JVM → machine code
Variables:    Named memory containers whose value can change
Types:        Primitive (actual value) vs Reference (pointer to object)
Memory:       1 byte = 8 bits | int = 4 bytes | long = 8 bytes
Big Numbers:  2^10 ≈ 10^3 | 2^30 ≈ 10^9 | 2^32 ≈ 4 × 10^9

Web:          Client → Server (auth → logic → DB) → Client
IP + Domain:  IP = numerical address | Domain = human name
DNS:          Translates domain → IP
MERN:         MongoDB + Express + React + Node (all JavaScript)

Goal:         Placements — DSA for logic, MERN for projects
Assignment:   Static HTML+CSS site in 1 week, no AI shortcuts
```

# Marquee Training — Day 2: MERN + DSA
**Date:** 12 May 2026

---

## Part A — MERN (HTML)

### 1. The Big Three: HTML vs CSS vs JavaScript

Every webpage you've ever visited is built from three layers working together:

| Layer | Technology | Responsibility | Real-world analogy |
|---|---|---|---|
| Structure | HTML | What elements exist on the page | The skeleton of a building |
| Styling | CSS | How those elements look | Paint, furniture, décor |
| Behaviour | JavaScript | How the page reacts and changes | Electricity, elevators, doors |

> **Example:** On YouTube, the video player box, title text, and like button all exist because of HTML. The colours, fonts, and layout are CSS. When you click like and it turns blue without refreshing the page — that's JavaScript.

---

### 2. Why HTML Exists

Before HTML, there was no standard way to structure content on the web. HTML gives browsers a common language to understand what something *is* — "this is a heading", "this is a paragraph", "this is an image" — so it can be rendered and understood consistently across Chrome, Firefox, Safari, and every other browser.

---

### 3. Core HTML Tags

#### Headings
```html
<h1>Main Title</h1>
<h2>Section Title</h2>
<h3>Subsection</h3>
<!-- h1 through h6, decreasing in size/importance -->
```
> **Rule:** Only one `<h1>` per page — it signals the main topic to both browsers and search engines (SEO).

#### Paragraphs
```html
<p>This is a block of text content.</p>
```

#### Links
```html
<a href="https://google.com">Go to Google</a>
<a href="https://google.com" target="_blank">Open in new tab</a>
```
- `href` — the destination URL
- `target="_blank"` — opens the link in a new tab instead of navigating away

#### Images
```html
<img src="photo.jpg" alt="A description of the image" />
```
- `src` — path to the image file
- `alt` — text shown if image fails to load; also used by screen readers for accessibility

#### Video and Audio
```html
<video src="clip.mp4" controls></video>
<audio src="song.mp3" controls></audio>
```
- `controls` adds the play/pause/volume UI automatically

#### Tables
```html
<table>
  <tr>                        <!-- table row -->
    <th>Name</th>             <!-- table header cell -->
    <th>Age</th>
  </tr>
  <tr>
    <td>Shuichi</td>          <!-- table data cell -->
    <td>20</td>
  </tr>
</table>
```

---

### 4. HTML Forms — In Depth

Forms are how websites collect input from users — login pages, search bars, checkout pages, contact forms, sign-up flows. All of that is built on `<form>`.

#### The `<form>` Tag and Its Attributes

```html
<form action="/submit" method="POST" target="_self">
  <!-- inputs go here -->
</form>
```

| Attribute | What it does | Example |
|---|---|---|
| `action` | URL where the form data is sent | `action="/login"` |
| `method` | How data is sent — `GET` (visible in URL) or `POST` (hidden in request body) | `method="POST"` |
| `target` | Where to show the response | `_self` (same tab), `_blank` (new tab) |

> **GET vs POST in plain terms:**
> - `GET` — data appears in the URL: `google.com/search?q=java`. Used for searches, filters — things you can bookmark or share.
> - `POST` — data is hidden in the request body. Used for passwords, payments, form submissions you wouldn't want in a URL.

---

#### Input Types

```html
<input type="text"     name="username"  placeholder="Enter your name" />
<input type="email"    name="email"     placeholder="you@example.com" />
<input type="password" name="pass"      placeholder="••••••••" />
<input type="number"   name="age"       min="1" max="120" />
<input type="date"     name="dob" />
<input type="file"     name="resume" />
<input type="submit"   value="Submit" />

<!-- Radio — same name groups them, only one can be selected -->
<input type="radio" name="gender" value="male" />   Male
<input type="radio" name="gender" value="female" /> Female

<!-- Checkbox — each has own name, multiple can be selected -->
<input type="checkbox" name="terms" /> I agree to terms
```

| Type | Use case |
|---|---|
| `text` | Names, usernames, general input |
| `email` | Email — browser validates `@` format automatically |
| `password` | Passwords — characters shown as dots |
| `number` | Age, quantity, score |
| `date` | Date picker — browser provides calendar UI |
| `radio` | "Pick one from a group" (gender, plan tier) |
| `checkbox` | "Tick any that apply" (interests, terms agreement) |
| `file` | Upload CV, image, document |
| `submit` | Sends the form |

---

#### Other Form Elements

```html
<!-- Label: links to input via for/id — clicking label focuses the input -->
<label for="email">Email Address</label>
<input id="email" name="email" type="email" />

<!-- Textarea: multi-line text (comments, bios, messages) -->
<textarea name="message" rows="4" placeholder="Your message..."></textarea>

<!-- Dropdown select -->
<select name="country">
  <option value="in">India</option>
  <option value="us">United States</option>
  <option value="jp">Japan</option>
</select>

<!-- Button types -->
<button type="submit">Submit Form</button>
<button type="reset">Clear All Fields</button>
<button type="button">Just a Button (JS handles it)</button>
```

---

#### Key Input Attributes

| Attribute | Purpose | Example |
|---|---|---|
| `name` | The key sent to the server with the value — **required for form submission** | `name="email"` |
| `id` | Unique identifier for that element on the page — used by labels and JavaScript | `id="emailInput"` |
| `placeholder` | Hint text shown inside the input before the user types | `placeholder="Enter email"` |
| `required` | Makes the field mandatory — browser blocks submission if empty | `required` |
| `value` | Pre-filled default value | `value="India"` |

> **`name` vs `id` — the common confusion:**
> - `id` is for the browser/CSS/JS to find and reference the element.
> - `name` is for the server to identify what data was submitted. If you forget `name`, the field's value never reaches the backend.

---

#### Full Form Example

```html
<form action="/submit" method="POST">

  <label for="email">Email</label>
  <input id="email" name="email" type="email" placeholder="you@example.com" required />

  <label for="msg">Message</label>
  <textarea id="msg" name="message" rows="4" placeholder="Write something..."></textarea>

  <label for="role">Role</label>
  <select id="role" name="role">
    <option value="dev">Developer</option>
    <option value="design">Designer</option>
  </select>

  <button type="submit">Send</button>

</form>
```

> **Real-world example:** Every login page you've used is exactly this. Gmail's login form has `type="email"` + `type="password"` + `type="submit"`. The `action` sends credentials to Google's auth server. The `method="POST"` keeps your password out of the URL.

---

### 5. Is HTML a "Language"?

HTML is a **markup language**, not a programming language. The distinction:

| Feature | Programming Language (Java, Python) | Markup Language (HTML) |
|---|---|---|
| Logic / conditions | ✅ `if`, `else`, `switch` | ❌ |
| Loops | ✅ `for`, `while` | ❌ |
| Functions | ✅ | ❌ |
| Purpose | Compute things, make decisions | Describe and structure content |

HTML *describes* what's on the page. It doesn't *think* or *decide* anything. That's what JavaScript is for.

---

### 6. Comments in HTML

```html
<!-- This is a comment — the browser ignores everything inside -->

<!-- Navigation Section -->
<nav>
  <a href="/">Home</a>
</nav>

<!-- TODO: add footer links later -->
```

**Why comments matter:**
- Future-you will forget why you wrote something a week later
- Other developers on your team need context
- Comments are standard in real codebases — treat it as a habit, not optional

> Comments don't appear on the rendered webpage, but they **are visible** in the browser's "View Source". Never put passwords or sensitive info in HTML comments.

---

## Part B — DSA (Java)

### Topics Practiced Today
- Pre-increment / post-increment / pre-decrement / post-decrement
- Loops
- Arrays
- if / else

---

### Increment and Decrement — Deep Dive

This is a classic interview trap. The key rule:

| Operator | Name | When the change happens |
|---|---|---|
| `++a` | Pre-increment | Increment first, then use the value |
| `a++` | Post-increment | Use the value first, then increment |
| `--a` | Pre-decrement | Decrement first, then use the value |
| `a--` | Post-decrement | Use the value first, then decrement |

---

#### The Expression from Class

```java
int a = 1;
int b = ++a + a++ + --a + a--;
```

Evaluate strictly **left to right**, tracking `a` at every step:

| Step | Expression Part | Value of `a` Before | Value Used | Value of `a` After |
|---|---|---|---|---|
| 1 | `++a` | 1 | **2** | 2 |
| 2 | `a++` | 2 | **2** | 3 |
| 3 | `--a` | 3 | **2** | 2 |
| 4 | `a--` | 2 | **2** | 1 |

```
b = 2 + 2 + 2 + 2 = 8
a = 1  (final value after all operations)
```

> **Interview tip:** When you see chained increment/decrement in an interview, slow down and trace it on paper step by step. Trying to hold it all in your head leads to mistakes. Examiners give this question specifically because people rush it.

**Simpler examples to build intuition:**

```java
int x = 5;
System.out.println(x++);  // prints 5, then x becomes 6
System.out.println(++x);  // x becomes 7 first, then prints 7
System.out.println(x--);  // prints 7, then x becomes 6
System.out.println(--x);  // x becomes 5 first, then prints 5
```

---

### Practice Platform

- **GeeksforGeeks (GFG)** — good for loops, arrays, if-else practice problems, topic-wise problem sets
- **LearnYard** — recommended by trainer for structured DSA practice and concept support

---

## Placement Advice from Trainer

### Multiple Resumes Strategy

Don't use a single resume for every application. Tailor it:

| Target | What to Highlight |
|---|---|
| Product company (Google, Amazon) | DSA projects, competitive programming, algorithms |
| Startup | Full-stack projects, speed of delivery, breadth of skills |
| Service company | Adaptability, team projects, communication |

**Keep a tracking sheet:**

| Date Applied | Company | Role | Resume Version | Status |
|---|---|---|---|---|
| 12 May | XYZ Startup | Full Stack Dev | v2 (projects-focused) | No response |
| 15 May | ABC Corp | SDE Intern | v1 (DSA-focused) | Interview scheduled |

> This matters because if you get an interview callback weeks later, you'll want to know exactly which resume they saw and what you emphasized. Without tracking, you walk in blind.

---

## Quick Revision Cheatsheet

```
HTML = structure | CSS = style | JS = behaviour

Form essentials:
  action   → where data goes (URL)
  method   → GET (visible in URL) or POST (hidden)
  name     → key sent to server (don't forget this)
  id       → used by labels and JavaScript
  required → enforces mandatory fields

Input types: text, email, password, number, date, radio, checkbox, file, submit
Other elements: label, textarea, select+option, button

HTML is a markup language — no logic, loops, or functions

Comments: <!-- like this -->

Increment rules:
  ++a → increment first, use after
  a++ → use first, increment after
  (same logic for --)

Class expression: a=1, b = ++a + a++ + --a + a-- → b=8, a=1

Practice: GFG + LearnYard
Resumes: multiple versions, track every application
```

# Marquee Training — Day 3: MERN + DSA
**Date:** 13 May 2026

---

## Part A — MERN

### 1. Why Learn HTML/CSS/JS When AI Exists?

This is the elephant in the room for anyone starting web dev in 2025+. Tools like Claude, Stitch, Copilot, and v0 can generate entire UIs in seconds. So why bother with fundamentals?

**Short answer: AI accelerates you. Fundamentals make you dangerous.**

Here's what breaks down if you skip the basics:

#### 1. You Can't Verify AI Output
AI is confidently wrong more often than you'd expect — outdated syntax, deprecated APIs, logic errors, security holes. Without fundamentals you have no filter. You'll ship broken code and not know why it broke.

> **Real-world analogy:** A calculator is useless if you don't understand arithmetic. You won't know when the answer is wrong.

#### 2. Real Work Is Mostly Debugging, Not Writing
At a company, the codebase already exists. Your job is reading it, tracing bugs, and modifying it without breaking things. AI can't debug for you because it can't see your runtime state, your specific environment, or your exact error.

> **Real-world example:** A CORS error, a broken auth cookie, a hydration mismatch in Next.js — these require you to understand *why* they happen, not just paste them into ChatGPT.

#### 3. Production Has Constraints AI Ignores
AI generates code that works. Production needs code that is **fast**, **secure**, **maintainable**, and **readable by a team of 5 in 6 months**. That gap is filled by fundamentals.

#### 4. Requirements Change Constantly
In real projects, the client changes their mind. The design shifts. A new feature conflicts with old code. If you don't understand the structure, every change risks breaking something else.

**The mental model to keep:**
```
AI = power tool
Fundamentals = the skill to use it without cutting your hand off
```

---

### 2. How a Real Project Gets Built

From idea to something live on the internet:

```
Idea → Tech Stack → Team/Roles → Design (Figma) → Frontend → Backend → Integration → Deploy
```

#### Typical Roles on a Team

| Role | Tools | Responsibility |
|---|---|---|
| UI/UX Designer | Figma | Wireframes, layouts, design system, component specs |
| Frontend Dev | React, Next.js | Converts design to working UI |
| Backend Dev | Node.js, Express | APIs, auth, database, business logic |
| QA / Tester | — | Finds bugs before users do |
| DevOps | AWS, Vercel, Docker | Deployment, CI/CD, infrastructure |

> In small startups and indie projects, one or two people wear all these hats. That's exactly why full-stack matters — you can ship the whole thing yourself.

---

### 3. Figma → Frontend → Backend: The Real Workflow

#### Step 1: Design in Figma
The designer produces exact specs — colors, spacing, font sizes, responsive behavior. The developer handoff includes assets and measurements. Nothing gets guessed.

#### Step 2: Frontend Builds the UI
The React developer converts those Figma screens into components. Everything runs locally on `http://localhost:3000` at first.

#### Step 3: Backend Builds the APIs
The backend developer creates endpoints — `/api/login`, `/api/posts`, `/api/user/:id`. These handle business logic and talk to the database.

#### Step 4: Integration
Frontend calls the backend APIs. This is where most real-world pain lives.

**Why integration is hard:**

| Problem | What It Means |
|---|---|
| Different environments | `localhost:5173` (dev) vs `yourdomain.com` (prod) — the URLs are different everywhere |
| CORS errors | Browser blocks requests between different origins |
| Auth complexity | Tokens expire, cookies don't transfer between domains, refresh logic is tricky |
| Different hosts | Frontend on Vercel, backend on Render — different domains, different configs |
| Data shape mismatches | Frontend expects `{ user: { name } }` but backend returns `{ data: { username } }` |

---

### 4. CORS — What It Actually Is

**CORS = Cross-Origin Resource Sharing**

A browser security rule: if your frontend and backend are on different origins (different domain, port, or protocol), the browser **blocks the request by default**.

```
Frontend: http://localhost:5173   ← Vite dev server
Backend:  http://localhost:5000   ← Express server

→ Browser sees two different origins → BLOCKS the request
```

The backend must explicitly say: "I allow requests from this frontend origin."

```javascript
// Express backend — adding CORS header
app.use(cors({ origin: "http://localhost:5173" }));
```

> **Real-world analogy:** CORS is like a nightclub bouncer. Your frontend is a guest. The bouncer (browser) checks if the backend (venue owner) has put your frontend on the guest list. If not — you're not getting in, regardless of how legitimate you are.

This doesn't exist in Postman or mobile apps — only browsers enforce it. That's why an API works fine in Postman but fails in your React app.

---

### 5. React Project Structure

```
src/
├── pages/          ← full screens (route-level)
│   ├── Home.jsx
│   ├── Login.jsx
│   └── Dashboard.jsx
│
├── components/     ← reusable UI building blocks
│   ├── Navbar.jsx
│   ├── Button.jsx
│   ├── Card.jsx
│   └── Modal.jsx
│
└── App.jsx         ← root component, routing lives here
```

**The rule:** Pages are *screens*. Components are *building blocks* that pages are assembled from.

> **Real-world analogy:** Pages are rooms in a house. Components are furniture — a chair can go in the bedroom, living room, or dining room. You build it once and reuse it everywhere.

---

### 6. Naming Conventions

These are universal across the industry — not optional preferences.

| Convention | Format | Used For | Example |
|---|---|---|---|
| camelCase | first word lowercase, rest capitalized | variables, functions, object keys | `getUserData`, `isLoggedIn`, `fetchPosts` |
| PascalCase | every word capitalized | React components, classes | `UserCard`, `LoginPage`, `AuthProvider` |
| kebab-case | all lowercase, words separated by `-` | CSS classes, file names, URLs | `user-card`, `login-page`, `/api/user-data` |
| SCREAMING_SNAKE | all caps, underscores | constants, env variables | `API_BASE_URL`, `MAX_RETRY_COUNT` |

> **Why this matters in teams:** When 4 developers are working on the same codebase, consistent naming means anyone can find, read, and modify any file. Inconsistent naming creates confusion and bugs.

---

### 7. DRY Principle — Don't Repeat Yourself

**DRY = Don't Repeat Yourself**

If the same logic appears in more than one place, it should be extracted into a function, component, or module.

**Wet (bad) example:**
```javascript
// Page 1
const res1 = await fetch("https://api.example.com/posts", {
  headers: { Authorization: `Bearer ${token}` }
});

// Page 2 — copy-pasted
const res2 = await fetch("https://api.example.com/users", {
  headers: { Authorization: `Bearer ${token}` }
});
```

**DRY (good) example:**
```javascript
// One reusable helper
async function apiFetch(endpoint) {
  return fetch(`https://api.example.com${endpoint}`, {
    headers: { Authorization: `Bearer ${token}` }
  });
}

// Used everywhere
const posts = await apiFetch("/posts");
const users = await apiFetch("/users");
```

Now if the base URL changes or the auth header format changes, you update **one place** instead of hunting through 10 files.

> **Real-world cost of ignoring DRY:** A bug in repeated code must be fixed in every copy. A bug in a shared function is fixed once. At scale, this is the difference between a 5-minute fix and a 2-day debugging session.

---

### 8. Relative vs Absolute Paths

#### Relative Path
Based on where the current file is located.

```
project/
├── index.html
├── style.css
└── images/
    └── logo.png
```

```html
<!-- From index.html -->
<link rel="stylesheet" href="./style.css" />   <!-- same folder -->
<img src="./images/logo.png" />                 <!-- into subfolder -->
<img src="../images/logo.png" />                <!-- one folder up -->
```

#### Absolute Path
Always starts from the root — doesn't depend on where the current file is.

```html
<img src="/images/logo.png" />                         <!-- from site root -->
<img src="https://cdn.example.com/images/logo.png" />  <!-- full URL -->
```

> **When to use which:** Relative paths for local project files. Absolute paths (full URLs) for external resources like CDNs, APIs, or third-party images.

---

### 9. Emmet Shortcut in VS Code

Emmet lets you write HTML abbreviations and expand them into full markup instantly.

```
.main ul>li*4
```
Expands to:
```html
<div class="main">
  <ul>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

**More useful Emmet shortcuts:**

| Shortcut | Output |
|---|---|
| `div.card` | `<div class="card"></div>` |
| `div#app` | `<div id="app"></div>` |
| `ul>li*3` | `<ul>` with 3 `<li>` items |
| `input[type=email]` | `<input type="email">` |
| `a{Click here}` | `<a href="">Click here</a>` |
| `!` | Full HTML5 boilerplate |

---

### 10. Why Next.js Is Better for SEO Than Plain React

#### The Problem with Plain React (CSR)
React by default is **Client-Side Rendered (CSR)**. The browser downloads a nearly empty HTML file, then runs JavaScript to build the page. When Google's crawler visits, it often sees that empty HTML — not your content.

```
Google Crawler visits React app:
HTML file: <div id="root"></div>   ← just an empty div
JavaScript runs → content appears
But crawler may not wait → sees nothing → poor SEO
```

#### How Next.js Fixes This

| Mode | How It Works | Best For |
|---|---|---|
| **SSR** (Server-Side Rendering) | HTML generated fresh on every request | Dynamic pages (dashboards, feeds) |
| **SSG** (Static Site Generation) | HTML generated once at build time | Blogs, landing pages, docs |
| **ISR** (Incremental Static Regeneration) | SSG pages rebuilt in background on a timer | Product pages, news sites |

```
Google Crawler visits Next.js page:
HTML file: <h1>Real content here</h1>  ← actual content, ready to read
Crawler sees content → indexes it → better SEO
```

**Other SEO wins in Next.js:**
- Easy `<head>` metadata per page (title, description, Open Graph for social sharing)
- Image optimization built-in (`next/image` serves correct size/format)
- Core Web Vitals benefits from faster first load

> **Real-world example:** Why do you think Vercel (the company behind Next.js) powers sites like Hulu, Twitch, and major e-commerce platforms? Their content needs to be indexed, fast, and SEO-friendly. Plain React can't do that out of the box.

---

## Part B — DSA (Java)

### What Was Practiced
7 questions on HackerRank + more on GeeksforGeeks covering strings and arrays.

---

### String Problems

#### 1. Reverse a String (Without Built-in Reverse)

**Approach:** iterate from the last index down to 0, build a new string.

```java
public static String reverseString(String s) {
    StringBuilder rev = new StringBuilder();
    for (int i = s.length() - 1; i >= 0; i--) {
        rev.append(s.charAt(i));
    }
    return rev.toString();
}
```

**Why `StringBuilder` and not `String`?**
`String` is immutable in Java — every `+` creates a new object in memory. `StringBuilder` is mutable, so appending inside a loop is O(N) total instead of O(N²).

```
"abc" reversed:
i=2 → 'c'
i=1 → 'b'
i=0 → 'a'
result → "cba"
```

| Input | Output |
|---|---|
| `"hello"` | `"olleh"` |
| `"java"` | `"avaj"` |
| `"a"` | `"a"` |

---

#### 2. Palindrome Check (Two Pointer)

**Palindrome:** reads the same forwards and backwards. `"madam"`, `"racecar"`, `121`.

**Approach:** use two pointers — one starting at index 0, one at the last index. Move them inward, compare at each step. If any mismatch → not a palindrome.

```java
public static boolean isPalindrome(String s) {
    int i = 0;
    int j = s.length() - 1;
    while (i < j) {
        if (s.charAt(i) != s.charAt(j)) return false;
        i++;
        j--;
    }
    return true;
}
```

**Dry run on `"madam"`:**

```
i=0, j=4 → 'm' vs 'm' ✓
i=1, j=3 → 'a' vs 'a' ✓
i=2, j=2 → loop ends (i not < j)
→ return true
```

**Dry run on `"hello"`:**

```
i=0, j=4 → 'h' vs 'o' ✗
→ return false immediately
```

> **Why two pointers?** You only need to compare halves — O(N/2) comparisons, which simplifies to O(N). The moment you find a mismatch you exit early, making it faster than building a reversed copy and comparing.

---

#### 3. String to Lowercase (Manual with ASCII)

```java
// Built-in way
return s.toLowerCase();

// Manual way (if interviewer asks "without built-in methods")
public static String toLower(String s) {
    StringBuilder result = new StringBuilder();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c >= 'A' && c <= 'Z') {
            result.append((char)(c + 32));  // ASCII: 'A'=65, 'a'=97, diff=32
        } else {
            result.append(c);
        }
    }
    return result.toString();
}
```

**ASCII reference:**

| Char | ASCII value |
|---|---|
| `'A'` | 65 |
| `'Z'` | 90 |
| `'a'` | 97 |
| `'z'` | 122 |
| Difference | **32** |

So `'A' + 32 = 97 = 'a'`. This is how `toLowerCase()` works under the hood.

---

### Array Problems

#### 4. Largest and Second Largest

**Pattern:** track two variables — `largest` and `secondLargest`. Update carefully in a single pass.

```java
public static int[] largestAndSecondLargest(int[] arr) {
    int largest = Integer.MIN_VALUE;
    int second  = Integer.MIN_VALUE;

    for (int x : arr) {
        if (x > largest) {
            second  = largest;   // old largest drops to second
            largest = x;         // new largest takes over
        } else if (x > second && x != largest) {
            second = x;          // new second without affecting largest
        }
    }
    return new int[] { largest, second };
}
```

**Dry run on `[3, 1, 4, 1, 5, 9, 2, 6]`:**

```
x=3  → largest=3,  second=MIN
x=1  → no change
x=4  → largest=4,  second=3
x=1  → no change
x=5  → largest=5,  second=4
x=9  → largest=9,  second=5
x=2  → no change
x=6  → no change (6 < second=5? No, 6>5 → second=6)
→ largest=9, second=6  ✓
```

**Edge cases to think about:**
- All elements the same → `second` stays `Integer.MIN_VALUE` (signal that no valid second exists)
- Array of size 1 → same situation
- Negative numbers → `Integer.MIN_VALUE` initializer handles this correctly

> **Interview tip:** Sorting the array and taking the last two elements works but is O(N log N). The single-pass approach above is O(N) — always mention this tradeoff.

---

## Mistakes to Actively Avoid

| Mistake | Why It Hurts |
|---|---|
| Copying code without understanding | You can't debug or modify it when requirements change |
| Skipping HTML/CSS/JS fundamentals | Integration, debugging, and team work all require them |
| Not learning to read errors | Console logs, stack traces, and network tab are your debugging tools |
| Ignoring integration | Anyone can build isolated frontend or backend — connecting them is the real skill |

---

## Quick Revision Cheatsheet

```
AI tools are useful — fundamentals make you able to use them correctly

Pipeline:  Idea → Stack → Design → Frontend → Backend → Integration → Deploy

CORS:      Browser blocks cross-origin requests by default
           Backend must whitelist the frontend origin
           Works fine in Postman; fails in browser without CORS headers

Structure: src/ → pages/ (screens) + components/ (building blocks)

Naming:    camelCase → variables, functions
           PascalCase → React components, classes

DRY:       Extract repeated logic into one reusable function

Paths:     ./file (relative, same folder) | /file (absolute, from root)

Next.js:   SSR/SSG pre-renders HTML → Google sees content → better SEO
           Plain React (CSR) → empty div on first load → worse SEO

DSA:
  Reverse string  → loop from last index down, StringBuilder
  Palindrome      → two pointers from both ends, compare inward
  toLower manual  → uppercase chars: char + 32 = lowercase (ASCII)
  Largest/Second  → single pass, track two vars, O(N)
```

---

## Practice Checklist

- [ ] Explain why fundamentals matter even with AI tools
- [ ] Explain the full project pipeline from design to deploy
- [ ] Explain CORS with a concrete example
- [ ] Distinguish camelCase vs PascalCase and when each is used
- [ ] Distinguish pages vs components in a React project
- [ ] Explain DRY with a before/after code example
- [ ] Code: reverse a string (no built-ins)
- [ ] Code: palindrome check (two pointers)
- [ ] Code: lowercase without `toLowerCase()`
- [ ] Code: largest and second largest in one pass

# Marquee Day 4 — Internet, Networking, Domains, HTML Semantics (Notes)

## Internet (what it is)

- A global “network of networks” that connects devices worldwide using standard rules (protocols) so they can exchange data.
- Core idea: **packets** move through routers across many networks to reach a destination.

## Types of Internet connections (common)

- **Fiber / Broadband**: fast, stable, low latency.
- **Cable / DSL**: medium speed (depends on area).
- **Mobile data (4G/5G)**: wireless, speed depends on signal.
- **Satellite**: works in remote areas, higher latency.

## Network (what it is)

- A set of connected devices that can share data/resources.
- Examples: home Wi‑Fi network, office LAN, college campus network.

### Types of networks (by size)

- **PAN** (Personal Area Network): phone + earbuds.
- **LAN** (Local Area Network): home/office.
- **MAN** (Metropolitan): city-wide.
- **WAN** (Wide Area Network): country/continent.

### Types of networks (by architecture)

- **Client–Server**: clients request, server provides (websites).
- **Peer-to-Peer (P2P)**: devices share directly (some file sharing).

## Internet vs Network (difference)

- **Network**: can be small/local (LAN), may not connect to the world.
- **Internet**: the largest WAN, made of many networks connected together.

---

## DNS (Domain Name System)

- DNS is like the **phonebook of the internet**.
- Converts a human-friendly domain (e.g., `google.com`) into an IP address (e.g., `142.250...`).

### Simple DNS flow

1. You type `example.com` in browser.
2. Browser/OS asks DNS resolver.
3. Resolver finds the IP (using cache + DNS servers).
4. Browser connects to that IP and loads the website.

---

## IP address vs MAC address

### IP address (Internet Protocol)

- Used for **routing across networks** (logical address).
- Can change (e.g., new Wi‑Fi, ISP change).

### MAC address (Media Access Control)

- Used for **local network delivery** (hardware/network card address).
- Usually fixed for a device’s network interface.

### Quick analogy

- IP = your **home address** (where to deliver globally)
- MAC = your **door/flat number** inside a building (local delivery)

---

## IPv4 vs IPv6

### IPv4

- Format: 4 numbers (0–255) like `192.168.1.1`
- ~4.3 billion addresses → **running out**.

### IPv6

- Format: hex groups like `2001:0db8:85a3::8a2e:0370:7334`
- Massive number of addresses → solves shortage.

---

## Domains (types) + where to get them

### Domain types

- **TLD** (Top-Level Domain): `.com`, `.org`, `.net`, `.in`
- **ccTLD** (country code): `.in`, `.uk`, `.us`
- **gTLD** (generic): `.com`, `.info`, `.tech`
- **Subdomain**: `blog.example.com`

### Where to buy/register domains

- Domain registrars: **GoDaddy, Namecheap, Google Domains (brand varies), Cloudflare Registrar, Hostinger**, etc.
- You pay yearly. You can also manage DNS records there.

---

## Hosting (and Hostinger)

- **Hosting** = renting server space/resources to store your website/app and make it available 24/7.
- Hostinger is a hosting provider that offers:
    - shared hosting, VPS, cloud hosting
    - domain registration
    - SSL options
    - easy control panel

---

## Browser + Rendering (how websites render)

### What is a browser?

- Software that requests web resources and displays them: Chrome, Firefox, Edge, Safari.

### What “render” means

- Convert HTML/CSS/JS into what you see on screen.

### Very simple rendering steps

1. Download HTML.
2. Parse HTML → create **DOM** (structure).
3. Download CSS → create **CSSOM** (styles).
4. DOM + CSSOM → **render tree**.
5. **Layout** (calculate sizes/positions).
6. **Paint** (draw pixels).
7. JS can modify DOM/CSS → re-render parts.

---

## HTTP vs HTTPS

### HTTP

- Data sent in plain text (can be read/modified by attackers on the network).

### HTTPS

- HTTP + encryption using **TLS/SSL**.
- Protects against eavesdropping and tampering.

---

## SSL/TLS (what, why)

- **SSL** is the older name; **TLS** is the modern protocol (people still say “SSL”).
- Used to:
    - Encrypt data (privacy)
    - Ensure integrity (no changes in between)
    - Authenticate the website via certificates

---

## Phishing attacks (what, why, how)

- Phishing = tricking people into giving passwords/OTP/card details via fake sites/messages.

### Common phishing methods

- Fake login pages (looks like Google/Instagram).
- Urgent messages: “Your account will be blocked.”
- Links with similar domain names: `g00gle.com`.

### How to protect

- Check the domain carefully.
- Don’t enter credentials from random links.
- Use password manager + 2FA.
- Verify HTTPS + certificate details (not enough alone, but helpful).

---

## “Fireballs” (clarification)

- If this refers to **firewalls** (most likely):
    - A **firewall** filters network traffic based on rules.
    - Helps block suspicious connections.

---

## SHA‑256 (hashing)

- **SHA‑256** is a cryptographic hash function.
- Converts data into a fixed 256-bit “fingerprint”.

### Key points

- Same input → same output.
- Small change in input → very different output.
- One-way: hard to reverse.

### Uses

- Password storage (usually with salt + slow hashing like bcrypt/argon2; SHA alone is not ideal for passwords).
- File integrity checks.
- Digital signatures (part of bigger systems).

---

## Data packets

- Data on the internet is split into **packets**.
- Each packet includes:
    - source IP, destination IP
    - part of the data (payload)
    - sequencing info so the receiver can reassemble

### Why packets?

- Efficient routing.
- If one packet is lost, only that piece is resent.

---

## `src` vs `href`

### `src` (source)

- Used when the tag **needs a file to load into the page**.
- Examples: `<img>`, `<script>`, `<iframe>`, `<audio>`, `<video>`

```html
<img src="photo.jpg" alt="My photo" />
<script src="app.js"></script>
```

### `href` (hyperlink reference)

- Used when the tag **links to another resource**.
- Examples: `<a>`, `<link>` (CSS), sometimes `<base>`

```html
<a href="https://example.com">Visit</a>
<link rel="stylesheet" href="style.css" />
```

---

## Progress tag (`<progress>`)

- Shows a progress bar.

```html
<label for="course">Course progress:</label>
<progress id="course" value="40" max="100">40%</progress>
```

---

## Lists: `<ul>` and `<ol>` (including nested lists)

### Unordered list (`<ul>`) = bullets

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
```

### Ordered list (`<ol>`) = numbering

```html
<ol>
  <li>Install VS Code</li>
  <li>Create index.html</li>
</ol>
```

### Nested list

```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </li>
  <li>Backend</li>
</ul>
```

---

## Semantic HTML (structure of a whole website)

Semantic tags describe **meaning** (better accessibility, SEO, and clean code).

### Common semantic tags

- `<header>`: top area (logo, nav)
- `<nav>`: navigation links
- `<main>`: main content (only one per page)
- `<section>`: themed group of content
- `<article>`: independent content (blog post, news)
- `<aside>`: side content (ads, related links)
- `<footer>`: bottom area (copyright, links)

---

## Mini project (semantic layout) — commented HTML

```html
<!-- Simple semantic website layout -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Mini Project</title>
  <!-- CSS file linked using href -->
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- Header: usually contains branding and navigation -->
  <header>
    <h1>Marquee Day 4 Project</h1>

    <!-- Nav: website navigation links -->
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Main: the unique main content of the page(eak hi hota hai puri website meh  -->
  <main>

    <!-- Section: grouped content by topic -->
    <section id="home">
      <h2>Home</h2>
      <p>This is a practice website to learn semantic HTML.</p>

      <!-- Progress example -->
      <p>Learning progress:</p>
      <progress value="60" max="100">60%</progress>
    </section>

    <section id="about">
      <h2>About</h2>

      <!-- Article: independent piece of content -->
      <article>
        <h3>What I learned</h3>
        <ul>
          <li>Internet vs Network</li>
          <li>DNS</li>
          <li>HTTP vs HTTPS</li>
        </ul>
      </article>

      <!-- Aside: related content (sidebar) -->
      <aside>
        <h3>Quick Links</h3>
        <ol>
          <li><a href="https://developer.mozilla.org/">MDN Docs</a></li>
          <li><a href="https://www.w3schools.com/">W3Schools</a></li>
        </ol>
      </aside>
    </section>

    <section id="contact">
      <h2>Contact</h2>

      <!-- Form + basic validation examples -->
      <form>
        <label>
          Email:
          <input type="email" name="email" required />
        </label>

        <label>
          Password:
          <input type="password" name="password" required minlength="8" />
        </label>

        <button type="submit">Submit</button>
      </form>
    </section>

  </main>

  <!-- Footer: bottom area -->
  <footer>
    <p>© 2026 Aryan</p>
  </footer>

  <!-- JS file linked using src -->
  <script src="app.js"></script>
</body>
</html>
```

---

## CV note: 2 projects (team + self)

### Why include both?

- **Team project** shows collaboration:
    - communication, Git workflow, code reviews, teamwork
    - how you contribute in real teams
- **Self project** shows independence:
    - you can plan, build, and finish end-to-end
    - problem-solving + consistency

### What they affect (skills/selection)

- Recruiters can judge:
    - real skill level (not only tutorial projects)
    - responsibility and ownership
    - ability to explain your work clearly

---

## Validation (what it means)

Validation = checking input/data is correct.

### Types

- **Client-side** (browser): HTML attributes like `required`, `minlength`, `type="email"`
- **Server-side**: backend checks again (important for security)

### Why validation matters

- Better user experience.
- Prevent bad data.
- Improves security (but never rely only on client-side).

---

## `div` vs `span`

### `<div>`

- Block-level container (takes full width by default).
- Used to group larger sections for styling/layout when no better semantic tag fits.

```html
<div class="card">
  <h3>Title</h3>
  <p>Description</p>
</div>
```

### `<span>`

- Inline container (stays in same line).
- Used to style small parts of text.

```html
<p>Hello, <span class="highlight">Aryan</span>!</p>
```

### Rule of thumb

- Prefer semantic tags first (`header`, `main`, `section`, etc.).
- Use `div`/`span` when you just need a wrapper for styling and there is no semantic meaning.

---

## Extra notes (important additions)

- **HTTPS does not mean a site is automatically safe** (phishing sites can also use HTTPS).
- DNS can be changed using DNS records like **A, AAAA, CNAME, MX**.
- For password security, use **strong passwords + 2FA**, and avoid reusing passwords.

## Git
- before there was git we used to give out file manually to anyone who needed it. so if the other person makes changes in the file then they have to again give the changes so that the file contents are consistent. which is not efficient.
- **example**:
  - suppose if there is file that needs constant changes as new technologies are intoduced so we need a dynamic version control system to keep the contents of the file consistent
  - if multiple people are working on a single project every one does not have the same file so there will be mismatches.

- ## VCS
  - ## What is Version Control System(VCS):
    - it keeps track of:
      - Who Changes it?
      - what was changed?
      - when the change was made?
      - why the change was made?
    
  - ## types of VCS:

    - local VCS - first VCS created in 1972(SCCS)
      - VCS done on a standalone device(1 System, 1 Version Control DB)
      - ## Problems:
        - if the changes are made it is still not with everyone working on it.
        - if you want a previous version you cannot access once the data is modified.
      - ## example: SCCS, RCS
    - centralized VCS 
      - a centralized server for a group where the data is stored(Multiple Systems, 1 Version Control DB(Server))
      - ## problems:
        - if the Server crashes the data cannot be accessed. 
      - ## example: CVS
    - Distributed VCS
      - a kind of vcs where everyone who is working on a same project pushes their modified code and whoever needs updated code they can just pull the updated code into their Systems. 
      - a Central repository where the centralized data is. and every system has the code and can access any version they need. anyone can commit and retrieve the updated data
      -  ## example: Git

## Git:
  - Normal vcs's stores the differences between the versions not the whole modified codes
  - git stores snapshots of code(the whole modified section)
  - git uses:
    - hashing
    - de-duplication
    - object storage
    - compression

  **Git has Three States:**
   1. working directory - current working directory
   2. staging area - make the changes ready to be committed
   3. git repository - commit
**GitHUB VS Git**:
    - **what it is:** git is the VCS. GitHUB is cloudbased hosting platform.
    - **type:** git is a type of Software. GitHUB is a website/platform.
    - **work:** git works locally on a standalone device. GitHUB works Online.
    - **MainPurpose:** git's work is to track changes and manage Versions. GitHUB store git repository Online on a cloud & enable collaboration
    - **Internet:** Git does not need internet connection. github mostly needs internet to function.
    - **Developed:** Linus Torvalds, 2005(git). GitHub,2008(github).
## CSS:
      -Types of CSS-
      1.Inline- Dis-
                  Dupliction of code,readablity,Messy
      2.Internal- Dis-
                  Cannot have css for multiple pages only for one page
      3.External
      Imp things in CSS
      1.Content-textediting,image layout,etc
      2.Box-Background editing
      3.Layout-1.Flex-1D
               2.Grid-2D
               3.Position-

## Flexbox:
    -it is a 1D