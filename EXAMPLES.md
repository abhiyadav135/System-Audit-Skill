# System Audit Examples

This document provides a concrete example of how to format and structure an issue audit report according to the required templates.

## Example Issue Report

## File: `/src/controllers/authController.ts`

### Issue: Weak Password Hashing & Missing Salt

Severity: CRITICAL

### What This Code Is Trying To Do
Securely store user passwords during the registration and authentication workflows.

### What Is Wrong
The implementation uses `md5` to hash the user's password without a salt before storing it in the database.
* *Simple Explanation*: MD5 is too fast and easily crackable. Anyone who gets access to the database can lookup precomputed hash tables (rainbow tables) to find the original passwords instantly.
* *Technical Explanation*: MD5 is a cryptographically broken hashing algorithm prone to collision attacks. Lacking a cryptographically secure random salt permits offline dictionary and rainbow table lookup attacks, yielding a high threat of credential exposure.

### Why This Happens
The code calls `crypto.createHash('md5').update(password).digest('hex')` directly, which yields a deterministic result for identical passwords across all user records.

### Why This Is Dangerous
If the user database is leaked (via SQL injection or backup exposure), attackers can crack millions of passwords per second using standard consumer GPUs.

### Real-World Failure or Exploit Scenario
An attacker performs an IDOR or SQL injection on the user profile endpoint, dumping the `users` table. The attacker extracts the MD5 hash `5f4dcc3b5aa765d61d8327deb882cf99`. By querying a free online reverse lookup table, they instantly retrieve the password: `"password123"`.

### What The Correct Production Implementation Should Look Like
Passwords must be hashed using a slow, resource-heavy algorithm like Argon2id or bcrypt, utilizing a unique, cryptographically random salt per user and a work factor parameter.

### Recommended Fix
Replace the legacy MD5 hashing block with the `bcrypt` library, configuring it with a salt work factor of at least 12.

### Improved Code Example
```typescript
import bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

export const hashPassword = async (password: string): Promise<string> => {
  return await bcrypt.hash(password, SALT_ROUNDS);
};

export const verifyPassword = async (password: string, hash: string): Promise<boolean> => {
  return await bcrypt.compare(password, hash);
};
```

### Tradeoffs
* *Current*: Super fast hashing execution (under 1ms), zero CPU overhead, but completely insecure.
* *Proposed*: High security, unique salts prevent rainbow tables. Requires ~100-200ms CPU time per login/register request, introducing minor compute cost and latency, but provides standard production protection.

### Additional Recommendations
* **Testing**: Add a unit test verifying that hashing the same password twice yields different hashes.
* **Observability**: Add audit logs on failed login attempts to monitor for brute-force attacks.
