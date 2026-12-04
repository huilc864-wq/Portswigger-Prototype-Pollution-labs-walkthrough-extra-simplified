# Prototype Pollution – PortSwigger Beginner-to-Practitioner Walkthrough

A beginner-friendly guide to understanding JavaScript prototype pollution, identifying vulnerable sources, finding gadgets, and solving PortSwigger Web Security Academy exercises.

**Scope:** Client-side and server-side prototype pollution.

**Tools:** Burp Suite, Burp's built-in browser, browser DevTools, DOM Invader, and Burp Repeater.

---

# 1. Understand the Fundamentals First

## 1.1 What is an object?

An object stores information using key-value pairs.

Example:

```javascript
const user = {
    username: "wiener",
    role: "user"
};
```

Here:

- `username` is a property.
- `"wiener"` is its value.
- `role` is another property.
- `"user"` is its value.

You can access these properties:

```javascript
user.username;
user.role;
```

## 1.2 What is a prototype?

JavaScript objects can inherit properties from another object.

Example:

```javascript
const user = {};

console.log(user.toString);
```

You did not define `toString` inside `user`.

However, JavaScript can find it through the object's prototype chain.

For ordinary objects, the shared prototype is commonly:

```javascript
Object.prototype
```

## 1.3 Understand the prototype chain

Consider:

```javascript
const user = {};
```

The relationship is:

```text
user
  |
  v
Object.prototype
  |
  v
null
```

When JavaScript looks for a property:

1. It checks the object itself.
2. If the property is missing, it checks the object's prototype.
3. It continues through the prototype chain.
4. If no matching property exists, it returns `undefined`.

Example:

```javascript
const user = {};

Object.prototype.role = "admin";

console.log(user.role);
```

Output:

```text
admin
```

Why?

- `user` does not have its own `role` property.
- JavaScript checks `Object.prototype`.
- It finds `role`.
- The inherited value is returned.

This is the basic idea behind prototype pollution.

## 1.4 What is prototype pollution?

Prototype pollution occurs when untrusted input modifies a prototype object.

For example:

```javascript
Object.prototype.role = "admin";
```

Now ordinary objects can inherit the `role` property.

**Important distinction:**

- Prototype pollution is the underlying vulnerability.
- A gadget is application code that uses an inherited property.
- A dangerous gadget can turn prototype pollution into another vulnerability, such as DOM XSS or privilege escalation.

---

# 2. Four Important Terms

| Term | Meaning |
|---|---|
| Source | Where the untrusted input enters the application. |
| Parser | Code that converts input into an object or properties. |
| Sink | Code that uses the polluted property. |
| Gadget | A property used by application code in a way that creates an exploitable effect. |

Example:

```text
URL parameter
     |
     v
Input parser
     |
     v
Object.prototype
     |
     v
config.transport_url
     |
     v
script.src
     |
     v
DOM XSS
```

This is the flow you should learn to recognize.

---

# 3. Client-Side Prototype Pollution

Client-side prototype pollution happens in the user's browser.

Common sources:

- URL query parameters.
- URL fragments.
- JSON input.
- Client-side object merging.
- Third-party JavaScript libraries.

Common gadgets:

- `transport_url`
- `sequence`
- `hitCallback`
- Properties passed into DOM APIs.
- Properties used to construct scripts or HTML.

## LAB 1 – Prototype Pollution via the URL

**Official learning-path exercise:** Prototype pollution via the URL.

**Objective:** Understand how URL parameters can become object properties.

### Example input

```text
/?__proto__[value]=foo
```

### Step-by-step walkthrough

1. Open the PortSwigger lab or learning-path exercise.
2. Inspect the URL and identify how query parameters are processed.
3. Look for JavaScript that reads the query string.
4. Determine whether a library converts URL parameters into object properties.
5. Submit a harmless test property through the URL.
6. Open browser DevTools.
7. Select the Console tab.
8. Inspect:

```javascript
Object.prototype
```

9. Check whether the test property appears.
10. If it does, you have confirmed that the browser's shared prototype was modified.

### Understand the result

The application has converted URL input into an object property.

If the parser allows a dangerous property path, it may modify the prototype instead of creating an ordinary property.

### Important lesson

The URL is the source.

The parser is responsible for turning the URL into object properties.

Do not confuse seeing a parameter in the URL with proving prototype pollution.

---

## LAB 2 – DOM XSS via client-side prototype pollution

**Official lab:** DOM XSS via client-side prototype pollution.

**Main concepts:**

- URL-based prototype pollution.
- `Object.prototype`.
- `transport_url`.
- Script element creation.
- DOM XSS.

**Objective:** Find a prototype pollution source and identify a property that the application uses to create a script element.

### Step 1 – Find the source

Open the lab in your browser.

Try the harmless test:

```text
/?__proto__[foo]=bar
```

### Step 2 – Verify the pollution

1. Open DevTools.
2. Select Console.
3. Enter:

```javascript
Object.prototype
```

4. Inspect the object.
5. Look for the `foo` property.
6. Confirm whether its value is `bar`.

If it appears, the source works.

### Step 3 – Find the gadget

1. Open the Sources tab.
2. Find the JavaScript files loaded by the page.
3. Locate:

```text
searchLogger.js
```

4. Inspect the `config` object.
5. Find where the code checks or reads:

```javascript
config.transport_url
```

6. Notice that the application does not define this property directly on the configuration object.
7. Find where the value is used to create a script element.

### Step 4 – Understand why this is dangerous

Consider the simplified code:

```javascript
const config = {};

if (config.transport_url) {
    const script = document.createElement("script");

    script.src = config.transport_url;

    document.body.appendChild(script);
}
```

Normally:

```javascript
config.transport_url
```

returns `undefined`.

But if the prototype contains that property, the configuration object can inherit it.

The application then uses the inherited value as the script source.

### Step 5 – Confirm the gadget

Use a harmless value in the lab:

```text
/?__proto__[transport_url]=foo
```

Then:

1. Open DevTools.
2. Select Elements.
3. Inspect the page's HTML.
4. Look for the dynamically created script element.
5. Check its `src` attribute.
6. Confirm that the value came from the inherited property.

### Step 6 – Complete the lab

PortSwigger's documented solution uses a `data:` URL as the script source to demonstrate JavaScript execution:

```text
/?__proto__[transport_url]=data:,alert(1);
```

### What you learned

The important part is not the payload.

It is the complete chain:

```text
URL
 |
 v
Prototype pollution
 |
 v
Inherited transport_url
 |
 v
script.src
 |
 v
JavaScript execution
```

**Key takeaway:** A property does not need to exist directly on an object to influence application behavior. JavaScript can retrieve it from the prototype chain.

---

## LAB 3 – DOM XSS via an alternative prototype pollution vector

**Official lab:** DOM XSS via an alternative prototype pollution vector.

**Main concepts:**

- Alternative prototype access.
- `constructor`.
- `prototype`.
- JavaScript property inheritance.
- DOM XSS gadget identification.

### Step 1 – Understand the alternative vector

The familiar way to access an object's prototype is:

```javascript
object.__proto__
```

However, JavaScript also provides another route:

```javascript
object.constructor.prototype
```

For an ordinary object:

```javascript
const user = {};

console.log(user.constructor.prototype === Object.prototype);
```

Expected output:

```text
true
```

This means both paths can refer to the same prototype.

### Step 2 – Understand why this matters

Developers sometimes block the string:

```text
__proto__
```

But blocking only that property name does not necessarily eliminate every route to the prototype.

The application must handle all unsafe property paths correctly.

### Step 3 – Inspect the source

1. Open the lab.
2. Inspect the JavaScript files.
3. Identify how URL input becomes object properties.
4. Look for an alternative prototype access path.
5. Check how the application handles the `constructor` and `prototype` properties.

### Step 4 – Understand the gadget

Your notes mention:

```javascript
manager.sequence
```

The important question is whether the application reads `sequence` from an object that does not define the property itself.

If the property is inherited, it may affect the expression that consumes it.

### Step 5 – Trace the execution

Follow this sequence in DevTools:

1. Find where `manager` is created.
2. Find where `manager.sequence` is read.
3. Identify the surrounding expression.
4. Determine whether the value is passed into `eval()`.
5. Understand how the expression is constructed.
6. Confirm which object property controls the result.

Your original note contains:

```text
/?__proto__.sequence=alert(1)-
```

Treat this as a lab-specific example, not a universal payload. The exact result depends on the surrounding JavaScript expression.

### What you learned

Prototype access is not limited to `__proto__`.

You must understand:

- `constructor`
- `prototype`
- `__proto__`
- Inheritance
- The property that application code actually reads

---

## LAB 4 – Client-side prototype pollution via flawed sanitization

**Official lab:** Client-side prototype pollution via flawed sanitization.

**Main concepts:**

- Key sanitization.
- Blocklists.
- Incomplete filtering.
- `transport_url` gadget.
- DOM XSS.

**Objective:** Understand why a poorly implemented sanitizer can fail to prevent prototype pollution.

### Step 1 – Test the normal source

Try the following harmless input:

```text
/?__proto__[foo]=bar
```

### Step 2 – Check the prototype

Open DevTools Console:

```javascript
Object.prototype
```

Check whether `foo` appears.

In this lab, the normal attempt is blocked.

### Step 3 – Inspect the JavaScript

1. Open the Sources tab.
2. Find the relevant JavaScript files.
3. Inspect:

```text
deparamSanitized.js
```

4. Find the sanitization function.
5. Inspect:

```text
searchLoggerFiltered.js
```

6. Find the `sanitizeKey()` function.
7. Understand which property names it attempts to block.

### Step 4 – Understand the sanitizer problem

A weak sanitizer may remove a forbidden substring only once.

For example:

```text
Input:  __pro__proto__to__
```

If the sanitizer removes the middle forbidden substring, the remaining text can become:

```text
__proto__
```

The dangerous property name has been reconstructed after filtering.

### Step 5 – Verify the bypass

Use the lab's documented test pattern:

```text
/?__pro__proto__to__[foo]=bar
```

Then:

1. Open DevTools Console.
2. Inspect `Object.prototype`.
3. Check whether `foo` now exists.
4. Confirm its value.
5. This proves that the sanitizer failed to block the dangerous property path.

### Step 6 – Identify the gadget

Return to the JavaScript source.

Find the code that reads:

```javascript
config.transport_url
```

Notice that the configuration object does not define this property directly.

This is the same type of gadget used in the basic client-side DOM XSS lab.

### Step 7 – Understand the complete chain

```text
Flawed sanitizer
       |
       v
Dangerous property path survives
       |
       v
Object.prototype modified
       |
       v
Inherited transport_url
       |
       v
Script source controlled
       |
       v
DOM XSS
```

### What you learned

Filtering dangerous strings is not a complete defense.

A sanitizer must handle:

- Repeated transformations.
- Nested properties.
- Alternative prototype access.
- Recursive input structures.

---

## LAB 5 – Client-side prototype pollution via browser APIs

**Official lab:** Client-side prototype pollution via browser APIs.

**Main concepts:**

- Browser API gadgets.
- Prototype pollution.
- DOM XSS.
- `Object.defineProperty()`.
- Browser API behavior.

### Step 1 – Understand browser API gadgets

Browser APIs are functions and objects provided by the browser.

Examples include:

- `fetch()`
- `Object.defineProperty()`
- DOM element methods.
- URL-related APIs.

Some APIs read optional properties from configuration objects.

If those properties are missing directly, inherited properties may influence their behavior.

### Step 2 – Find the source

1. Open the lab.
2. Inspect URL parameters and JavaScript.
3. Look for input that becomes an object property.
4. Test whether the application allows a harmless property to reach `Object.prototype`.
5. Confirm the result in DevTools.

### Step 3 – Identify the gadget

1. Inspect the loaded JavaScript.
2. Look for browser API calls.
3. Check the configuration objects passed into those calls.
4. Identify properties that are not explicitly defined.
5. Determine whether inherited properties influence the API.

### Step 4 – Understand the defense

The lab demonstrates that developers may identify a dangerous gadget and attempt to patch it.

However, a patch that protects only one route may leave another route available.

### Step 5 – Complete the lab

Follow the official manual solution or use DOM Invader to identify the source and gadget.

The goal is to demonstrate that a browser API can act as a gadget even when the application does not explicitly create a dangerous HTML element.

### What you learned

Do not search only for:

```text
innerHTML
eval()
document.write()
```

Browser APIs can also contain useful gadgets.

---

## LAB 6 – Client-side prototype pollution in third-party libraries

**Official lab:** Client-side prototype pollution in third-party libraries.

**Main concepts:**

- Third-party JavaScript.
- Minified source code.
- Prototype pollution gadgets.
- DOM Invader.

### Step 1 – Understand the problem

Web applications often import external JavaScript libraries.

For example:

```text
Website
  |
  +-- Application JavaScript
  |
  +-- Third-party library
  |
  +-- Browser APIs
```

A vulnerability may exist inside a library rather than the application's own source code.

### Step 2 – Open the lab

1. Open the lab in Burp's built-in browser.
2. Open DevTools.
3. Find the DOM Invader tab.
4. Enable the prototype pollution option.
5. Reload the page.

### Step 3 – Find a source

1. Allow DOM Invader to inspect the page.
2. Check the identified prototype pollution sources.
3. Review the source information.
4. Select the relevant source for gadget discovery.

### Step 4 – Find a gadget

1. Use the Scan for gadgets function.
2. Wait for the scan to complete.
3. Inspect the identified property access.
4. Determine which third-party library uses the property.
5. Understand how that property reaches a DOM XSS sink.

### Step 5 – Complete the lab

PortSwigger recommends DOM Invader because the relevant gadget is difficult to spot in minified third-party JavaScript.

Use the lab's provided exploit server to deliver the generated proof of concept to the lab victim.

### What you learned

Third-party libraries are part of the application's attack surface.

A tester should inspect both application code and imported libraries.

---

# 4. Server-Side Prototype Pollution

Server-side prototype pollution occurs in a server-side JavaScript environment, commonly Node.js.

The main difference:

| Client-side | Server-side |
|---|---|
| Runs in the browser. | Runs on the server. |
| Inspect with browser DevTools. | Usually inspect through HTTP responses and behavior. |
| Common impact: DOM XSS. | Possible impact: privilege escalation or other server-side vulnerabilities. |
| Browser state is usually reset by reloading. | Pollution may persist for the lifetime of the server process. |

**Important:** Server-side testing requires more caution. A polluted property can break application functionality or affect other requests handled by the same process.

---

## LAB 7 – Detecting server-side prototype pollution without polluted property reflection

**Official lab:** Detecting server-side prototype pollution without polluted property reflection.

**Main concepts:**

- Node.js.
- Express.
- JSON input.
- `Object.prototype`.
- Status code override.
- Non-destructive detection.

**Objective:** Prove prototype pollution through a change in server behavior, even when the polluted property does not appear in the response.

### Step 1 – Log in

The Academy provides these lab credentials:

```text
Username: wiener
Password: peter
```

Log in to your own lab account.

### Step 2 – Find the address-change request

1. Open your account page.
2. Find the billing or delivery address form.
3. Submit an ordinary address update.
4. Open Burp Proxy.
5. Select HTTP history.
6. Find:

```http
POST /my-account/change-address
```

7. Inspect the request body.
8. Notice that the application sends JSON.

### Step 3 – Send the request to Repeater

1. Right-click the request.
2. Select Send to Repeater.
3. Inspect the JSON body.
4. Add a harmless property under `__proto__`.

Example:

```json
{
  "__proto__": {
    "foo": "bar"
  }
}
```

Keep the other required address fields in the request.

### Step 4 – Understand the response

Send the request.

The response may not show the `foo` property.

Do not immediately conclude that prototype pollution failed.

Why?

The application may be vulnerable even if the polluted property is not reflected in the returned object.

### Step 5 – Find an observable behavior

1. Modify the JSON syntax temporarily so the server returns an error.
2. Send the request.
3. Inspect the response body.
4. Notice that the error object contains a `status` property.
5. Compare the HTTP response status with the status shown inside the JSON error object.

This difference is important.

### Step 6 – Test the status property

Restore valid JSON.

Use a distinctive status value in the prototype property:

```json
{
  "__proto__": {
    "status": 555
  }
}
```

Keep the other required fields.

### Step 7 – Trigger the error again

1. Send the valid request to apply the test.
2. Modify the JSON syntax to trigger the same error.
3. Send the request again.
4. Inspect the error response.
5. Compare the status-related values with your earlier response.

If the distinctive value appears where the error handler expects the inherited status, the pollution has affected server behavior.

### Why does this work?

The server's error-handling code reads a property named `status`.

If the error object does not define that property itself, JavaScript may find it through the prototype chain.

### What you learned

You can detect prototype pollution through an observable behavior change, even when the polluted property is not directly reflected.

**Professional lesson:** Prefer non-destructive detection methods. Avoid random property changes that could damage a server process.

---

## LAB 8 – Privilege escalation via server-side prototype pollution

**Official lab:** Privilege escalation via server-side prototype pollution.

**Main concepts:**

- Node.js.
- Express.
- JSON object merging.
- Inherited authorization properties.
- Privilege escalation.

**Objective:** Understand how unsafe object merging can affect authorization logic.

### Step 1 – Log in

Use the Academy-provided account:

```text
Username: wiener
Password: peter
```

### Step 2 – Find the vulnerable feature

1. Open the account page.
2. Find the address-change form.
3. Submit a normal address update.
4. Capture the request in Burp.
5. Find:

```http
POST /my-account/change-address
```

6. Send it to Repeater.

### Step 3 – Understand the input processing

Inspect the JSON body.

The application accepts user-controlled data and merges it into a server-side object.

The important question is:

**Does the server safely handle special property names during the merge?**

### Step 4 – Find the pollution source

Use the lab's JSON input to test whether an inherited property can be added to the server-side prototype.

Do not assume that simply sending a JSON key named `__proto__` always pollutes a prototype.

The vulnerable behavior comes from how the application processes or merges the parsed data.

### Step 5 – Identify the gadget

The authorization logic checks an administrative property.

Your notes identify:

```text
isAdmin
```

Understand the difference between these two checks:

```javascript
user.isAdmin
```

and:

```javascript
Object.hasOwn(user, "isAdmin")
```

The first can return an inherited property.

The second checks whether the object owns the property directly.

### Step 6 – Understand the impact

If authorization logic trusts an inherited administrative property, the application may treat an ordinary account as an administrator.

### Step 7 – Complete the lab

Follow the official lab's documented workflow to verify the privilege change, access the admin functionality, and complete the lab's required account-management task.

### What you learned

Prototype pollution can become an access-control vulnerability when authorization checks trust inherited properties.

**Important defensive lesson:** Authorization checks should not rely blindly on properties that can be inherited.

---

## LAB 9 – Bypassing flawed input filters for server-side prototype pollution

**Official lab:** Bypassing flawed input filters for server-side prototype pollution.

**Main concepts:**

- Server-side object merging.
- Input filters.
- Property-key sanitization.
- Prototype pollution.
- Privilege escalation.

### Step 1 – Find the vulnerable request

1. Log in to the lab.
2. Open the account page.
3. Submit an address update.
4. Capture the request in Burp.
5. Send it to Repeater.

### Step 2 – Understand the filter

The application attempts to prevent dangerous prototype-related property names.

Inspect how the input is processed.

Ask:

- Which property names are blocked?
- Is filtering applied to every nested property?
- Is the input checked before or after decoding?
- Is sanitization recursive?

### Step 3 – Understand the weakness

A filter can fail when it checks only one representation of a property name or does not process nested structures correctly.

A security filter should validate the final property structure, not just search for a particular string.

### Step 4 – Confirm the source

Use the lab's documented test cases to establish whether a dangerous property path survives the filter.

Check the server response and the observable behavior.

### Step 5 – Identify the gadget

The lab uses a server-side authorization property.

Understand how the application reads that property and why inherited values matter.

### Step 6 – Complete the lab

Follow the official lab solution to verify the privilege escalation and complete the required task.

### What you learned

Blocking one dangerous string is not enough.

Developers must prevent unsafe object merging and validate nested data structures.

---

# 5. Important Techniques From the Learning Path

These are learning exercises and detection techniques. They are not all separate standalone labs.

## 5.1 Prototype pollution through `constructor.prototype`

Example:

```javascript
const user = {};

console.log(user.constructor);
console.log(user.constructor.prototype);
```

Explanation:

1. `user` is an ordinary object.
2. Its `constructor` property refers to the `Object` constructor.
3. The constructor has a `prototype` property.
4. That property refers to `Object.prototype`.

The important relationship is:

```javascript
user.constructor.prototype === Object.prototype
```

This is why blocking only `__proto__` is insufficient.

## 5.2 Status code override

The server may read an inherited `status` property while constructing an error response.

A distinctive status value can reveal whether the prototype has been modified.

Remember:

- Trigger an ordinary error first.
- Record the baseline response.
- Apply a controlled test.
- Trigger the same error again.
- Compare the result.

## 5.3 JSON spaces override

Express has a configuration option called:

```text
json spaces
```

It controls indentation in JSON responses.

If the application reads this option from an object that inherits polluted properties, the JSON formatting may change.

**What to observe:**

- Original JSON response formatting.
- Formatting after the test.
- Whether the change is consistent.

Use Burp's Raw response view. The normal formatted view may hide indentation differences.

## 5.4 Charset override

Another detection technique involves the character encoding used when parsing request bodies.

The learning path explains how inherited properties can affect the behavior of request-processing code.

The important concept is that prototype pollution can change configuration values that the application did not explicitly define.

---

# 6. Extra Learning Exercises Worth Completing

These exercises build the knowledge needed for the harder labs.

| Exercise | What you learn |
|---|---|
| What is an object in JavaScript? | Object properties and values. |
| What is a prototype in JavaScript? | Shared prototype objects. |
| How does object inheritance work in JavaScript? | Inherited properties. |
| The prototype chain | How JavaScript searches for properties. |
| Accessing an object's prototype using `__proto__` | Prototype access. |
| Modifying prototypes | How prototype properties change. |
| Prototype pollution sources | Where pollution begins. |
| Prototype pollution sinks | Where polluted values are used. |
| Prototype pollution gadgets | How inherited properties affect application behavior. |
| Finding client-side sources using DOM Invader | Automated source discovery. |
| Finding client-side gadgets using DOM Invader | Automated gadget discovery. |
| Preventing changes to prototype objects | Defensive coding. |

Official learning path:

https://portswigger.net/web-security/learning-paths/prototype-pollution

---

# 7. Burp Suite and Browser DevTools Workflow

## Client-side testing

1. Open the lab in Burp's built-in browser.
2. Inspect the URL and page behavior.
3. Open DevTools.
4. Select Sources.
5. Inspect the JavaScript files.
6. Identify URL parsing and object-merging code.
7. Find properties read by the application.
8. Inspect the relevant DOM or browser API sink.
9. Use DOM Invader to help identify sources and gadgets.
10. Confirm the result inside the Academy lab.

## Server-side testing

1. Log in to the Academy lab.
2. Use the application normally.
3. Capture JSON requests in Burp Proxy.
4. Send relevant requests to Repeater.
5. Inspect the JSON body.
6. Understand how the server processes the object.
7. Use non-destructive detection techniques.
8. Compare baseline and modified responses.
9. Record the observed behavior.
10. Reset the lab if its state becomes unusable.

---

# 8. Common Beginner Mistakes

1. **Thinking `__proto__` is the entire vulnerability**

   It is only one way of accessing a prototype.

2. **Confusing a source with a gadget**

   The source introduces the property. The gadget uses it.

3. **Assuming every inherited property is dangerous**

   The application must use the property in a way that causes an impact.

4. **Assuming JSON automatically pollutes prototypes**

   `JSON.parse()` alone does not necessarily modify `Object.prototype`. Unsafe processing or merging is often the critical step.

5. **Ignoring the JavaScript source code**

   The most important information is often in the code that reads the polluted property.

6. **Using DOM Invader without understanding the result**

   Automation helps find sources and gadgets, but you should still understand the execution chain.

7. **Testing server-side properties carelessly**

   Server-side pollution can persist for the lifetime of a process and affect other requests.

8. **Confusing object properties with inherited properties**

   `Object.hasOwn()` helps distinguish an object's own properties from inherited ones.

---

# 9. Defensive Measures

## Use safer objects

For dictionaries that do not need inheritance:

```javascript
const config = Object.create(null);
```

This creates an object without the normal `Object.prototype` in its prototype chain.

## Check own properties

Instead of trusting:

```javascript
if (user.isAdmin) {
    // authorization logic
}
```

Use an explicit own-property check where appropriate:

```javascript
if (Object.hasOwn(user, "isAdmin") && user.isAdmin === true) {
    // continue with additional authorization checks
}
```

This is not a replacement for proper server-side authorization.

## Avoid unsafe merging

Do not blindly merge untrusted input into application configuration or authorization objects.

## Validate input structures

Use strict schemas and validate nested properties.

## Block dangerous keys as defense in depth

Pay attention to:

- `__proto__`
- `constructor`
- `prototype`

A blocklist alone is not a complete fix.

## Freeze prototypes when appropriate

JavaScript provides:

```javascript
Object.freeze(Object.prototype);
```

This can prevent modifications to the shared prototype, but should be considered carefully because it can affect application compatibility.

---

# 10. Recommended Study Order

Follow this sequence instead of jumping straight into the hardest lab.

1. JavaScript objects and properties.
2. Prototypes and inheritance.
3. Prototype chain.
4. Accessing and modifying prototypes.
5. Prototype pollution via URL.
6. Prototype pollution via JSON input.
7. Sources, sinks, and gadgets.
8. DOM XSS via client-side prototype pollution.
9. Alternative prototype pollution vector.
10. Flawed client-side sanitization.
11. Browser API gadgets.
12. Third-party library gadgets.
13. Server-side prototype pollution.
14. Non-destructive server-side detection.
15. Privilege escalation.
16. Flawed server-side input filters.

---

# 11. Final Knowledge Checklist

Before considering yourself comfortable with prototype pollution, make sure you can explain:

- [ ] What is a JavaScript object?
- [ ] What is `Object.prototype`?
- [ ] What is the prototype chain?
- [ ] What is the difference between an own and inherited property?
- [ ] What is `__proto__`?
- [ ] What is `constructor.prototype`?
- [ ] What is a prototype pollution source?
- [ ] What is a prototype pollution sink?
- [ ] What is a gadget?
- [ ] How can URL parameters become object properties?
- [ ] Why can unsafe object merging be dangerous?
- [ ] Why does `JSON.parse()` alone not automatically pollute a prototype?
- [ ] How can a polluted property lead to DOM XSS?
- [ ] How can a polluted property affect server-side authorization?
- [ ] How does DOM Invader help identify sources and gadgets?
- [ ] How can developers prevent prototype pollution?

---

# 12. Official PortSwigger References

**Main learning path:**

https://portswigger.net/web-security/learning-paths/prototype-pollution

**Core concepts:**

- https://portswigger.net/web-security/prototype-pollution
- https://portswigger.net/web-security/prototype-pollution/client-side
- https://portswigger.net/web-security/prototype-pollution/server-side

**Official labs:**

1. DOM XSS via client-side prototype pollution
2. DOM XSS via an alternative prototype pollution vector
3. Client-side prototype pollution via flawed sanitization
4. Client-side prototype pollution in third-party libraries
5. Client-side prototype pollution via browser APIs
6. Privilege escalation via server-side prototype pollution
7. Detecting server-side prototype pollution without polluted property reflection
8. Bypassing flawed input filters for server-side prototype pollution

---

## Final takeaway

Prototype pollution is not simply about injecting `__proto__`.

A proper vulnerability analysis requires four things:

1. **Source:** Where does the untrusted input enter?
2. **Pollution:** Can it modify a prototype?
3. **Gadget:** Where does the application read the inherited property?
4. **Impact:** What does the application do with that property?

If you can explain those four stages for every lab, you are learning the vulnerability rather than just memorizing payloads.
