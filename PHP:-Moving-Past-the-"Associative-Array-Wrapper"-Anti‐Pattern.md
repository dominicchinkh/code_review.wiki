In PHP development, it is common to need a function that returns multiple distinct pieces of data. Historically, developers solved this by wrapping everything inside a single associative array containing nested arrays.

While this approach requires minimal setup, it introduces type ambiguity, violates the Single Responsibility Principle, and breaks IDE autocompletion. This document outlines why we avoid nested array returns and how to implement clean alternatives.

## The Anti-Pattern

Consider a function tasked with calculating or retrieving two distinct data sets (e.g., numbers and fruits) and grouping them into a multi-dimensional array:

```php
// Returning an untyped, nested associative array
function getNumberAndFruit(): array
{
   $numbers = [1, 2, 3];
   $fruits = ["a" => "apple", "b" => "banana"];

   return [
       "numbers" => $numbers,
       "fruits" => $fruits
   ];
}
```

## Why This Causes Technical Debt

### Zero Type Safety & Structure Contracts

An array return type of `array` tells the consumer absolutely nothing about its contents. Is it a list of strings? Does it contain the key `key`? Are the keys lowercase? If a teammate modifies the key `numbers` to `numerical_values` inside the function, the rest of the application will silently break at runtime.

### Violation of Single Responsibility (SRP)

If a single function is baking two completely unrelated datasets, it is likely doing too much. This makes the function harder to reuse, isolate, and unit test.

### IDE Blindness (No Autocomplete)

When a function returns an untyped array wrapper, downstream consumers must manually look inside the source code of the function to see what keys exist. The IDE cannot provide autocompletion for `$result['fruits']`, leading to typo bugs like `$result['fuits']`.

## The Modern Standards

Instead of returning an untyped associative matrix, use one of the two architectural patterns below.

### Approach A: Function Decomposition (Single Responsibility)

If the two datasets do not depend on each other and are consumed independently, split them into dedicated, highly focused functions.

```PHP
//  Preferred: Discrete functions with narrow responsibilities

/**
 * @return array<int>
 */
function getNumber(): array
{
    return [1, 2, 3];
}

/**
 * @return array<string, string>
 */
function getFruit(): array
{
    return ["a" => "apple", "b" => "banana"];
}
```

Why this is better: Each function does exactly one thing, returns a predictable shape, and can be reused independently across the codebase.

### Approach B: Typed Data Transfer Objects (DTOs)

If the datasets must be returned together (e.g., they represent a synchronized payload from an external API or a single complex database query), encapsulate them in a structured Data Transfer Object (DTO).

```PHP
//  Preferred: Explicit structure via a DTO

readonly class Product
{
    /**
     * @param array<int> $numbers
     * @param array<string, string> $fruits
     */
    public function __construct(
        private array $numbers,
        private array $fruits,
    ) {}

    /**
     * @return array<int>
     */
    public function getNumbers(): array
    {
        return $this->numbers;
    }

    /**
     * @return array<string, string>
     */
    public function getFruits(): array
    {
        return $this->fruits;
    }
}

/**
 * @return Product
 */
function getNumberAndFruit(): Product
{
   $numbers = [1, 2, 3];
   $fruits = ["a" => "apple", "b" => "banana"];

   return new Product($numbers, $fruits);
}
```

Why this is better: The return type hint is now explicit `Product`. The IDE immediately knows exactly what methods are available, properties are read-only to prevent accidental mutation, and the data contract is locked down.

