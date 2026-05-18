Function names are the primary user interface for our codebase. Well-named functions allow engineers to read code like prose, while poorly named functions force reviewers to dive deep into implementation details just to understand intent.

This document outlines the function naming patterns that **must be avoided**, along with their clean alternatives.

## Non-Verb Function Names

### Avoid: Nouns or Adjectives alone

Functions represent an *action* or a *transformation*. When a function name lacks a verb, it looks like a variable or a class property, confusing the reader about what the code actually does.

```php
// Avoid: What does this do? Fetch it? Delete it? Create it?
function product() { ... }
function activeUsers() { ... }
```

### Do This Instead: Prefix with a clear verb

Always start your function name with an active verb that explicitly declares the operation being performed.

```PHP
//  Preferred: Intent is unmistakable
function getProduct() { ... }
function fetchActiveUsers() { ... }
```

## Vague Action Words

### Avoid: Overused, generic words like handle, process, or manage

Names like `handlePostAction` or `processData` are ambiguous. They tell the reader that something is happening, but conceal the exact business logic.

```PHP
// Avoid: Too vague to be useful
function handlePostAction($post) { ... }
function processPayload($data) { ... }
```

### Do This Instead: Use precise Domain Verbs

Be specific about what the handling or processing actually entails.

```PHP
//  Preferred: Precision narrows down the function's scope
function saveUser($post) { ... }
function validateUser($data) { ... }
```

## The "And" Trap (Multi-Responsibility Names)

### Avoid: Names containing And, Or, or Then

If you find yourself putting "And" inside a function name (e.g., `validateAndEmailAndSave`), you aren't just dealing with a bad name - you are dealing with a violation of the Single Responsibility Principle (SRP).

```PHP
// Avoid: The function is trying to do too many jobs at once
function validateUserAndSaveToDatabaseAndSendWelcomeEmail(User $user) { ... }
```

### Do This Instead: Decompose into discrete steps

Break the bloated function down into atomic operations, and coordinate them via a higher-level orchestrator.

```PHP
//  Preferred: Small, single-purpose functions
function validateUser(User $user): bool { ... }
function saveUser(User $user): void { ... }
function sendWelcomeEmail(User $user): void { ... }
```

To tie those atomic steps together cleanly, the higher-level orchestrator should read like a high-level summary of the business process. It shouldn't worry about how to save a user or how to send an email - it just delegates to the single-purpose functions.

```PHP
function registerNewUser(User $user): void
{
    // 1. Delegate Validation
    if (!validateUser($user)) {
        throw new InvalidArgumentException("User registration failed validation rules.");
    }

    // 2. Delegate Command (wrap in a database transaction for safety)
    DB::transaction(function () use ($user) {
        saveUser($user);
    });

    // 3. Delegate Side Effect
    sendWelcomeEmail($user);
}
```

Anyone can look at `registerNewUser` and understand the exact 3-step registration pipeline in less than 5 seconds without getting bogged down by raw SQL or email HTML logic. If your validation rules change tomorrow, you only touch `validateUser()`. The orchestrator remains completely untouched.

## Misleading Intent (Side-Effect Hiding)

### Avoid: Query prefixes (get, is, has) that secretly mutate data

A function starting with `get` or `is` is universally understood to be a Query - it should read data and return it without changing the state of the application. Hiding a write/mutation operation inside a getter is a dangerous side effect.

```PHP
// Avoid: The name implies a safe check, but it secretly changes state!
function isTokenValid($token) {
    // ... validation logic ...
    $this->database->delete($token); // Hidden side effect!
    return false;
}
```

### Do This Instead: Separate Queries from Commands

If a function changes state, its name must reflect that command. If it only checks state, keep it pure.

```PHP
//  Preferred: Clear command name if it mutates data
function invalidateExpiredToken($token) { ... }
```

## Redundant Context (Naming Stutter)

### Avoid: Repeating class context inside the method name

When a method belongs to a specific class, the class name already provides context. Repeating that context inside the function name creates unnecessary noise.

```PHP
class OrderRepository 
{
    // Avoid: "Order" is repeated redundantly
    public function fetchOrderById($id) { ... }
}
```

### Do This Instead: Trust the Object's Context

Let the object invocation handle the context naturally. `$orderRepo->fetch($id)` reads significantly cleaner than `$orderRepo->fetchOrderById($id)`.

```PHP
class OrderRepository 
{
    //  Preferred: Clean and contextual
    public function fetch($id) { ... }
}
```
