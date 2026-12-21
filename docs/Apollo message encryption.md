# Apollo: message encryption

Dec 21, 2026 · @Jesse

A message’s `content` blob is encrypted the way PGP encrypts email: a random session key encrypts the body, and that key is then encrypted separately for each person allowed to read it. Here those readers are the recipient and the sender.

## How it works

The scheme follows OpenPGP (RFC 9580) with X25519 keys, adapted to Apollo’s identity keys and blob format.

1. **Session key:** the sender picks a random key used for this message only, and encrypts the body with it.
2. **Key wrapping:** the sender encrypts the session key twice, once for the recipient and once for themselves. Each copy is wrapped with a key derived from an X25519 exchange between a one-time key and that reader’s key.
3. **Reading:** a reader unwraps their copy of the session key, then decrypts the body.

The sender’s own copy lets them read their sent messages later. The message’s `signature` already proves who sent it, so the blob carries no signature of its own.

## Keys and algorithms

Apollo identities are Ed25519 keys. For encryption, each key is converted to its X25519 form with the standard map from RFC 7748, as libsodium’s `crypto_sign_ed25519_pk_to_curve25519` and `crypto_sign_ed25519_sk_to_curve25519` do.

| Part | Algorithm | Notes |
| --- | --- | --- |
| Key exchange | X25519 | A fresh one-time keypair for every message |
| Key derivation | HKDF-SHA256, no salt | Input: one-time public key, reader’s X25519 public key, shared secret. Info: `Apollo X25519`. Output: 32 bytes |
| Key wrapping | AES-256 key wrap (RFC 3394) | Wraps the 32-byte session key into 40 bytes |
| Body | AES-256-GCM | 12-byte random nonce, 16-byte tag |

OpenPGP uses the same key derivation with the info string `OpenPGP X25519`. Apollo uses its own string, so keys derived for one system can never be reused in the other.

## The encrypted blob

The blob is raw bytes, not JSON, laid out in this order:

| Bytes | Field | Contents |
| --- | --- | --- |
| 0 | Version | `01` |
| 1–32 | One-time key | The one-time X25519 public key |
| 33–72 | Recipient’s copy | The session key, wrapped for the recipient |
| 73–112 | Sender’s copy | The session key, wrapped for the sender |
| 113–124 | Nonce | 12 random bytes for AES-256-GCM |
| 125–end | Body | The encrypted body followed by its 16-byte tag |

The fixed part adds 141 bytes, so the body can be at most 524,147 bytes before encryption.

## Encrypting

1. Convert the recipient’s and the sender’s Ed25519 public keys to X25519.
2. Generate a random 32-byte session key and a random 12-byte nonce.
3. Encrypt the body with AES-256-GCM, using the session key and nonce. The additional authenticated data is the recipient’s raw 32-byte Ed25519 key followed by the sender’s.
4. Generate a one-time X25519 keypair.
5. For the recipient, then the sender:
   1. Compute the shared secret: X25519 of the one-time secret key and the reader’s X25519 public key.
   2. Derive a 32-byte wrapping key with HKDF-SHA256 from the one-time public key, the reader’s X25519 public key and the shared secret, in that order.
   3. Wrap the session key with AES-256 key wrap.
6. Discard the one-time secret key and the session key.
7. Assemble the blob as laid out above, store it, and put its CID in the message’s `content`.

## Decrypting

1. Check that the message’s `signature` verifies and that the blob’s CID matches `content`.
2. Convert your own Ed25519 secret key to X25519.
3. Pick your copy: the recipient’s copy if you are `recipient`, or the sender’s copy if you are `sender`.
4. Compute the shared secret and the wrapping key the same way as when encrypting, then unwrap the session key. If unwrapping fails its integrity check, discard the blob.
5. Decrypt the body with AES-256-GCM, using the message’s `recipient` and `sender` keys as the additional authenticated data. If the tag doesn’t verify, discard the blob.

The additional authenticated data ties the body to one sender and one recipient. If someone copies another person’s encrypted blob into a message of their own, decryption fails, because the keys in the new message don’t match. Plain PGP is known to be vulnerable to this kind of forwarding.

## Known limits

- **No forward secrecy.** As with PGP, anyone who gets the recipient’s or the sender’s identity key can decrypt every past message between them. Since keys can’t be replaced, a leaked key exposes that whole history.
- **One key does two jobs.** The same identity key signs and, once converted, decrypts. This is common practice with libsodium, but it goes against the usual advice to keep separate keys. A separate encryption key would need its own field in the head.
- **Size shows.** The blob’s length reveals the body’s length to within a byte unless clients pad the body before encrypting.
- **Only the content is hidden.** The message’s `recipient`, `sender` and `time` stay public, as the Apollo spec notes.
