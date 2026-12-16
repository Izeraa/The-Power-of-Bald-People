# Root security idea

A future extra layer for the root user, on top of the normal
password. Simple to remember, hard to reuse.

## The idea

The person chooses a base password and two countries. The
password generates a SHA-256, and the current time in those two
countries changes the position and the characters taken from
that hash. The password that works now is not the same one an
hour from now, even though the person only memorizes the base
and the countries.

It is a relative of the temporary authenticator code, with its
own signature: countries instead of a number. Whoever steals
the typed password in one moment cannot reuse it later, because
the countries' clocks have moved.

## Care in the design

- **Synchronized clocks:** server and person must agree on the
  time. A small tolerance window, accepting the previous and the
  next hour, avoids locking root out over a few minutes of drift.
- **Countries are seasoning, not the secret:** there are few
  combinations, so the strength must come from the base password.
- **SHA-256 is too fast for storing passwords:** the base should
  be kept with a slow password hash such as Argon2 or bcrypt.
  SHA-256 can join the time mixture, but not as the vault.
- **Recovery:** if the person forgets the countries or a clock
  breaks, there must be a local rescue path, or root stays locked
  out of their own company.

Status: idea for the future, not implemented.
