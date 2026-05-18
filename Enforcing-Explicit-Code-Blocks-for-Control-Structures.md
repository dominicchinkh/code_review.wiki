In PHP, the interpreter allows you to omit curly braces `{}` for control structures (`if`, `else`, `elseif`, `foreach`, `while`) if the body contains only a single statement. 

While this brace-less syntax offers minor brevity, it introduces severe architectural risks, and acts as a breeding ground for catastrophic maintenance bugs. This document outlines why **explicit code blocks are an requirement** for our codebase.

## The Anti-Pattern

Below are examples of code that, while syntactically valid in PHP, violate the coding standards:

```php
// ANTI-PATTERN: Omitting braces for single statements
if ($user->hasDiscount())
    $total = calculateDiscount($user);
else
    $total = calculateStandardRate();

// ANTI-PATTERN: Single-line formatting compaction
if ($isExpired) return false;
```

## The Core Risks of Brace-less Control Structures

### The "Goto Fail" Vulnerability (The Dangling Statement)
The most dangerous aspect of brace-less control structures is how easily they break during routine maintenance. If an engineer attempts to add a second action (such as a log statement) to a brace-less block, only the first line is governed by the condition. The second line executes every single time, completely independent of the if check.

Consider this maintenance update:

```PHP
// Dangerous bug introduced during a routine patch:
if ($user->isAdmin())
    $session->grantAccess();
    Log::info("Admin access granted to user: " . $user->id); // This executes for EVERY user!
```

Because PHP relies on semicolon terminators rather than indentation to define blocks, the logging statement runs globally. This exact structural pattern was the root cause of [Apple's infamous "Goto Fail" SSL security vulnerability](https://www.codecentric.de/en/knowledge-hub/blog/curly-braces), where an un-braced dangling statement bypassed critical authentication logic entirely.

### Poor Visual Framing
As engineers, we spend far more time reading code than writing it. Braces provide clear, standardized visual anchors. They allow our brains to immediately frame the boundaries of a logical branch when skimming through a file.

Without braces, lines of code visually blend together, forcing developers to look closer at indentation levels to deduce the execution flow.

## The Standard: Explicit Block Encapsulation

Every control structure - regardless of how many lines it contains - must be enclosed in a fully formed block using curly braces. I adhere to the [PER Coding Style (formerly PSR-12)](https://www.php-fig.org/psr/psr-12/#5-control-structures) standard for structural placement.

```PHP
//  PREFERRED: Clean, unambiguous, and safe for future modification
if ($user->hasDiscount()) {
    $total = calculateDiscount($user);
} else {
    $total = calculateStandardRate();
}

//  PREFERRED: Even short return structures get explicit blocks
if ($isExpired) {
    return false;
}
```

## Why This Architecture Wins:

* Defensive Against Merges: Git merge conflicts are significantly less likely to accidentally break logic when structural bounds are explicitly defined by braces.

* Safe Refactoring: Any engineer can add debugging statements, profiling markers, or secondary commands inside the block without accidentally changing the structural logic of the application.

* Intentionality: It eliminates any ambiguity regarding which lines are conditionally executing.
