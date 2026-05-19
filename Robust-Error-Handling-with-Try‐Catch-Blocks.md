Exception handling is a critical pillar of defensive engineering. When written poorly, `try...catch` blocks can mask critical bugs, swallow system failures, and make debugging production environments nearly impossible. When written well, they gracefully handle failures, maintain system stability, and log clear forensic data.

This document outlines the architectural standards and best practices for using `try...catch` blocks in PHP applications.

## The Bad Habits (Anti-Patterns)

Before looking at how to write them correctly, avoid these common patterns during code reviews:

```php
// ANTI-PATTERN 
try {
    // Bloated try blocks
    $user = $this->userRepo->find($id);
    $invoice = $this->billingService->createInvoice($user);
    $this->emailService->sendInvoice($invoice);

// Broad catching
} catch (\Exception $e) {

    // Silent swallowing
    //   Dead silence. The system failed, but no one will ever know why.
}
```

## Core Best Practices

### Rule 1: Keep the Try Block Tiny

A try block should only encapsulate lines of code that you actively expect might fail under normal runtime conditions (e.g., network dropouts, database timeouts, file operations).

If you put 20 lines of procedural code inside a single try block, you lose granular control. It becomes incredibly difficult to figure out exactly which line threw the error when it lands in your catch block.

### Rule 2: Catch Specific Exceptions, Not the Base Class

Avoid catching the top-level generic `\Exception` or `\Throwable` unless you are writing a global framework-level error handler. Catching generic exceptions accidentally intercepts critical system errors (like running out of memory or syntax typos) that should actually be allowed to fail fast.

```PHP
// Avoid: Catching everything indiscriminately
catch (\Exception $e)
```

```PHP
//  Preferred: Catching predictable failure points
catch (RecordNotFoundException $e)
catch (GatewayTimeoutException $e)
```

### Rule 3: Never Swallow Exceptions Silently

An empty catch block is a ticking time bomb. If an operation fails, you must either:

* Log the contextual forensics so engineers can fix it.

* Fall back to a safe, predictable default state.

* Re-throw the exception (or a wrapped version of it) up the stack.

### Rule 4: Leverage Custom Domain Exceptions

Don't rely on PHP's default exceptions for business logic failures. Create clear, semantic Domain Exceptions. This makes your codebase read like documentation and allows callers higher up the stack to catch specific business errors differently.

```PHP
//  Preferred: Creating specialized domain errors
class PaymentGatewayMaintanenceException extends \RuntimeException {}
class InsufficientFundsException extends \DomainException {}
```

### Rule 5: Use finally for Resource Cleanup

If your try block opens a file handle, a network socket, or allocates a temporary resource, use the finally block to close it. The finally block is guaranteed to execute even if an exception is thrown or [a return statement is hit](https://www.php.net/manual/en/language.exceptions.php), preventing memory leaks.

## The Gold Standard Example

Here is how a defensive, highly scannable, and clean error-handling structure looks in production:

```PHP
namespace App\Services;

use App\Exceptions\PaymentFailedException;
use App\Exceptions\UserNotFoundException;
use InvalidArgumentException;
use Log;

class BillingOrchestrator
{
    public function processUserSubscription(int $userId, float $amount): bool
    {
        // 1. Keep business validation outside the try/catch (Fail Fast)
        if ($amount <= 0) {
            throw new InvalidArgumentException("Subscription amount must be positive.");
        }

        // 2. Isolate the risky operation in a tight, readable try block
        try {
            $this->paymentGateway->charge($userId, $amount);
            return true;

        } catch (InsufficientFundsException $e) {

            // Contextual mitigation: Log calmly, notify user gracefully
            Log::warning("Subscription failed due to funds", ['user_id' => $userId]);
            $this->notificationService->promptCardUpdate($userId);
            return false;

        } catch (GatewayTimeoutException | NetworkException $e) {

            // Multi-catch structure: Log as a system degradation error and escalate
            Log::error("Payment gateway unreachable. Triggering queue retry.", [
                'user_id' => $userId,
                'error'   => $e->getMessage()
            ]);
            
            // Wrap and re-throw an architecture-specific exception to preserve data lineage
            throw new PaymentFailedException("Subscription processing deferred due to provider outage.", 503, $e);
            
        } finally {
            // Clean up connections regardless of success or failure
            $this->paymentGateway->disconnect();
        }
    }
}
```

### Why this structure wins:
Separation of Intent: Input validation happens instantly at the top. The actual execution layer is isolated.

Granular Strategy: It handles a customer-level mistake (`InsufficientFunds`) completely differently from an infrastructure infrastructure crash (`GatewayTimeout`).

Preserved Lineage: By passing `$e` as the third argument into `PaymentFailedException`, the original stack trace is retained, preventing data loss during debugging.
