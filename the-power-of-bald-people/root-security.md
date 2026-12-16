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

## Internal comparative clock

An internal clock compares the expected time window so a few
minutes of drift do not lock root out. The cost is real: instead
of one valid password, three exist at the same time (previous,
current and next hour), and guessing gets three chances per try.
The price is paid by keeping the window small and the base
password strong.

## Against brute force

The mixture makes a captured or leaked password lose value
quickly, because time moves. Against an attacker trying millions
of combinations against the server right now, three companions
are needed:

- **Slow hash** keeping the base, Argon2 or bcrypt, so each try
  costs dearly.
- **Attempt limits** with growing waits, making the online
  attack unfeasible.
- **Short time window**, so the valid password changes before
  the attack gets anywhere.

Together: the two-country mixture makes the password a moving
target, and the companions make each shot expensive and slow.
Brute force against a moving target, shooting slowly, is a fight
the attacker loses.

Status: idea for the future, not implemented.
