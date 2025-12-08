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
<p>Consider the simple case where you created a password-protected document to share it with your colleague. You can easily email the encrypted document to your colleague, but most likely, you cannot email them the password. The reason is that anyone with access to their mailbox would access both the password-protected document and its password. Therefore, you need to think of a different way, i.e., channel, to share the password. Unless you think of a secure, accessible channel, one solution would be to meet in person and communicate the password to them.</p>
<ul>
<li>Same key for encryption &amp; decryption</li>
<li>Fast, ideal for bulk data</li>
<li>Key distribution is the challenge</li>
</ul>
<p><strong>Common Algorithms</strong></p>
<ul>
<p>Examples of symmetric encryption are DES (Data Encryption Standard), 3DES (Triple DES) and AES (Advanced Encryption Standard).</p>
<li>AES (128/192/256)</li>
<p>was adopted as a standard in 2001. Its key size can be 128, 192, or 256 bits.</p>
<li>DES</li>
<p>was adopted as a standard in 1977 and uses a 56-bit key. With the advancement in computing power, in 1999, a DES key was successfully broken in less than 24 hours, motivating the shift to 3DES.</p>
<li>3DES</li>
<p> is DES applied three times; consequently, the key size is 168 bits, though the effective security is 112 bits. 3DES was more of an ad-hoc solution when DES was no longer considered secure. 3DES was deprecated in 2019 and should be replaced by AES; however, it may still be found in some legacy systems.</p>
<li>Blowfish / Twofish</li>
<li>RC4 <em>(deprecated)</em></li>
</ul>
<hr />
<h3>✅ <strong>Asymmetric Encryption</strong></h3>
<p>Unlike symmetric encryption, which uses the same key for encryption and decryption, asymmetric encryption uses a pair of keys, one to encrypt and the other to decrypt, as shown in the illustration below. To protect confidentiality, asymmetric encryption or asymmetric cryptography encrypts the data using the public key; hence, it is also called public key cryptography.</p>
<p>Examples are RSA, Diffie-Hellman, and Elliptic Curve cryptography (ECC). The two keys involved in the process are referred to as a public key and a private key. Data encrypted with the public key can be decrypted with the private key. Your private key needs to be kept private, hence the name.</p>
<p>Asymmetric encryption tends to be slower, and many asymmetric encryption ciphers use larger keys than symmetric encryption. For example, RSA uses 2048-bit, 3072-bit, and 4096-bit keys; 2048-bit is the recommended minimum key size. Diffie-Hellman also has a recommended minimum key size of 2048 bits but uses 3072-bit and 4096-bit keys for enhanced security. On the other hand, ECC can achieve equivalent security with shorter keys. For example, with a 256-bit key, ECC provides a level of security comparable to a 3072-bit RSA key.</p>
<p>Asymmetric encryption is based on a particular group of mathematical problems that are easy to compute in one direction but extremely difficult to reverse. In this context, extremely difficult means practically infeasible. For example, we can rely on a mathematical problem that would take a very long time, for example, millions of years, to solve using today’s technology.</p>
<p>We will visit various asymmetric encryption ciphers in the next room. For now, the important thing to note is that asymmetric encryption provides you with a public key that you share with everyone and a private key that you keep guarded and secret.</p>
<p><h2>Summary of New Terms</h2>
Alice and Bob are fictional characters commonly used in cryptography examples to represent two parties trying to communicate securely. Symmetric encryption is a method in which the same key is used for both encryption and decryption. Consequently, this key must remain secure and never be disclosed to anyone except the intended party. Asymmetric encryption is a method that uses two different keys: a public key for encryption and a private key for decryption.</p>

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

