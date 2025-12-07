<h1><strong>🔐 Cryptography Basics</strong></h1>
<p>A foundational overview of cryptographic concepts used in cybersecurity, networking, and secure communications.</p>
<hr />

<h2>Terms</h2>
<ul>
<li>Plaintext is the original, readable message or data before it’s encrypted. It can be a document, an image, a multimedia file, or any other binary data.</li>
<li>Ciphertext is the scrambled, unreadable version of the message after encryption. Ideally, we cannot get any information about the original plaintext except its approximate size.</li>
<li>Cipher is an algorithm or method to convert plaintext into ciphertext and back again. A cipher is usually developed by a mathematician.</li>
<li>Key is a string of bits the cipher uses to encrypt or decrypt data. In general, the used cipher is public knowledge; however, the key must remain secret unless it is the public key in asymmetric encryption.</li>
<li>Encryption is the process of converting plaintext into ciphertext using a cipher and a key. Unlike the key, the choice of the cipher is disclosed.</li>
<li>Decryption is the reverse process of encryption, converting ciphertext back into plaintext using a cipher and a key. Although the cipher would be public knowledge, recovering the plaintext without knowledge of the key should be impossible (infeasible).</li>
</ul>
<hr />

<h2>Types of Ciphers</h2>
<p>Cryptographic ciphers fall into several major categories based on how they transform data
</p>
<ul>
<h3>Substitution Ciphers
Replace one symbol with another.
</h3>
<li>Caesar Cipher — shift letters by a fixed amoun
</li>
<li>ROT13 — special case of Caesar
</li>
<li>Monoalphabetic Cipher — one fixed substitution alphabe
</li>
<li>Vigenère Cipher — uses a repeating key to shift letters
</li>
</ul>
<hr />

<h2><strong>1. What Cryptography Protects</strong></h2>
<p>Cryptography supports the four core security goals:</p>
<ul>
<li><strong>Confidentiality</strong> — Prevent unauthorized access</li>
<li><strong>Integrity</strong> — Detect unauthorized changes</li>
<li><strong>Authentication</strong> — Verify identity</li>
<li><strong>Non‑repudiation</strong> — Prevent denial of actions</li>
</ul>
<hr />
<h2><strong>2. Types of Cryptography</strong></h2>
<h3>✅ <strong>Symmetric Encryption</strong></h3>
<p>Symmetric encryption, also known as symmetric cryptography, uses the same key to encrypt and decrypt the data, as shown in the figure below. Keeping the key secret is a must; it is also called private key cryptography. Furthermore, communicating the key to the intended parties can be challenging as it requires a secure communication channel. Maintaining the secrecy of the key can be a significant challenge, especially if there are many recipients. The problem becomes more severe in the presence of a powerful adversary; consider the threat of industrial espionage, for instance.</p>
<ul>
<li>Same key for encryption &amp; decryption</li>
<li>Fast, ideal for bulk data</li>
<li>Key distribution is the challenge</li>
</ul>
<p><strong>Common Algorithms</strong></p>
<ul>
<li>AES (128/192/256)</li>
<li>3DES</li>
<li>Blowfish / Twofish</li>
<li>RC4 <em>(deprecated)</em></li>
</ul>
<hr />
<h3>✅ <strong>Asymmetric Encryption</strong></h3>
<ul>
<li>Uses a <strong>public key</strong> + <strong>private key</strong></li>
<li>Enables secure key exchange &amp; digital signatures</li>
</ul>
<p><strong>Common Algorithms</strong></p>
<ul>
<li>RSA</li>
<li>ECC</li>
<li>Diffie‑Hellman</li>
<li>ElGamal</li>
</ul>
<hr />
<h3>✅ <strong>Hashing</strong></h3>
<ul>
<li>One‑way function</li>
<li>Used for integrity, passwords, signatures</li>
</ul>
<p><strong>Common Algorithms</strong></p>
<ul>
<li>SHA‑256 / SHA‑3</li>
<li>MD5 <em>(broken)</em></li>
<li>SHA‑1 <em>(broken)</em></li>
<li>bcrypt / scrypt / Argon2 <em>(password hashing)</em></li>
</ul>
<hr />
<h2><strong>3. Encryption Modes</strong></h2>
<h3><strong>Common AES Modes</strong></h3>

Mode | Description | Secure?
-- | -- | --
ECB | Each block encrypted independently | ❌ No
CBC | Chained blocks | ✅ Yes
CTR | Counter mode | ✅ Yes
GCM | Counter + authentication | ✅ Best

