# JWT authentication bypass via algorithm confusion

*This is a write-up of a PortSwigger Web Security Academy lab. It documents practice work in a lab environment, not a finding in a production system.*

## Setup

The application used JSON Web Tokens for session handling. Tokens were signed with RS256, an asymmetric algorithm: the server holds a private key to sign, and publishes the matching public key so that anyone can verify a token's signature. I had a low-privileged account, and the server's public key was available.

## What I tried

I captured the login request in Burp Suite and looked at the token. Decoding the header and the payload showed the usual claims, including a role field. Nothing in the payload was worth changing on its own, because the signature protected it.

The interesting part was the header: it named the algorithm, RS256. The question was whether the server checked that the algorithm matched the key it was verifying with, or simply followed whatever the header said.

## The vulnerability

The server trusted the algorithm named in the token header. I switched the header from RS256 to HS256, a symmetric algorithm where one shared secret is used both to sign and to verify. Then I signed the token myself, using the server's public key as that secret.

The server verified the signature with the same public key, so under HS256 the signature I had made was valid. From there I changed the role in the payload to admin, signed again, and the application accepted the token and gave me admin access.

In short: anyone who knows the public key, which is public by design, can sign their own tokens, because the server lets the token choose the algorithm.

## Impact

Full account takeover at the privilege level of any role the token names. In this lab it meant admin access. In a real application the same weakness would let anyone who can register an account escalate to administrator and reach whatever that role can see or change.

## Remediation

- Pin the expected algorithm on the server and reject tokens whose header names anything else. The token header should never decide how verification happens.
- Keep signing and verification key material separate by type, so that a public key can never be used as an HMAC secret.
- Verify the signature before reading any claim, and never trust role or permission claims that are not covered by a valid signature from the expected algorithm.
