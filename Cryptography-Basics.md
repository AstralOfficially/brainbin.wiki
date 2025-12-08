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

<h2>Summary of New Terms</h2>
<p>Alice and Bob are fictional characters commonly used in cryptography examples to represent two parties trying to communicate securely. Symmetric encryption is a method in which the same key is used for both encryption and decryption. Consequently, this key must remain secure and never be disclosed to anyone except the intended party. Asymmetric encryption is a method that uses two different keys: a public key for encryption and a private key for decryption.</p>
<h2>Numerical Example</h2>
<p>In the [Cryptography Basics](https://tryhackme.com/r/room/cryptographybasics) room, we explained the modulo operation and said it plays a significant role in cryptography. In the following simplified numerical example, we see the RSA algorithm in action:</p>
<ol>
<li>Bob chooses two prime numbers: p = 157 and q = 199. He calculates n = p × q = 31243.</li>
<li>With ϕ(n) = n − p − q + 1 = 31243 − 157 − 199 + 1 = 30888, Bob selects e = 163 such that e is relatively prime to ϕ(n); moreover, he selects d = 379, where e × d = 1 mod ϕ(n), i.e., e × d = 163 × 379 = 61777 and 61777 mod 30888 = 1. The public key is (n,e), i.e., (31243,163) and the private key is $(n,d), i.e., (31243,379).</li>
<li>Let’s say that the value they want to encrypt is x = 13, then Alice would calculate and send y = xe mod n = 13163 mod 31243 = 16341.</li>
<li>Bob will decrypt the received value by calculating x = yd mod n = 16341379 mod 31243 = 13. This way, Bob recovers the value that Alice sent.</li>
</ol>

<p>The proof that the above algorithm works can be found in [modular arithmetic](https://www.britannica.com/science/modular-arithmetic) and is beyond the scope of this module. It is worth repeating that in this example, we picked a three-digit prime number, while in an actual application, p and q would be at least a 300-digit prime number each.</p>


<ul>
<li>Uses a <strong>public key</strong> + <strong>private key</strong></li>
<li>Enables secure key exchange &amp; digital signatures</li>
</ul>
<p><strong>Common Algorithms</strong></p>
<ul>
<li>RSA</li>
<p>The math behind RSA comes up relatively often in CTFs, requiring you to calculate variables or break some encryption based on them. Many good articles online explain RSA, and they will give you almost all of the information you need to complete the challenges. One good example of an RSA CTF challenge is the [Breaking RSA](https://tryhackme.com/r/room/breakrsa) room.</p>
<p>There are some excellent tools for defeating RSA challenges in CTFs. My favourite is [RsaCtfTool](https://github.com/Ganapati/RsaCtfTool), which has worked well for me. I’ve also had some success with [rsatool](https://github.com/ius/rsatool).</p>
<p>You need to know the main variables for RSA in CTFs: p, q, m, n, e, d, and c. As per our numerical example:</p>
<ol>
<li>p and q are large prime numbers</li>
<li>n is the product of p and q</li>
<li>The public key is n and e</li>
<li>The private key is n and d</li>
<li>m is used to represent the original message, i.e., plaintext</li>
<li>c represents the encrypted text, i.e., ciphertext</li>
</ol>
<p>Crypto CTF challenges often present you with a set of these values, and you need to break the encryption and decrypt a message to retrieve the flag.</p>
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

<hr />
<h1>🔐 Hybrid Cryptography: Why We Combine Asymmetric and Symmetric Encryption</h1>
<h2>🧩 Intuition Through Analogy</h2>
<p>To understand why modern secure communication uses <em>both</em> asymmetric and symmetric cryptography, imagine the following scenario:</p>
<p>You and a friend share a <strong>secret code</strong> for communicating. You also have a set of <strong>instructions</strong> explaining how to use that code. The challenge is simple but critical:</p>
<p><strong>How do you send those instructions to your friend without anyone else being able to read them?</strong></p>
<h3>✅ The Solution</h3>
<p>Your friend sends you a <strong>lock</strong> that only <em>they</em> can open. You place the instructions inside an <strong>indestructible box</strong>, secure it with their lock, and send it back. Once your friend receives the box, they unlock it with their <strong>key</strong> and read the instructions. Now both of you can communicate privately using the secret code.</p>
<p>This is the essence of hybrid cryptography.</p>
<hr />
<h2>🔄 Analogy → Cryptography Mapping</h2>

Analogy Element | Cryptographic Concept
-- | --
Secret Code | Symmetric encryption cipher + symmetric key
Lock | Public key
Lock’s Key | Private key
Indestructible Box | Secure transmission channel (e.g., TLS handshake)


<h3>Why This Matters</h3>
<ul>
<li><strong>Asymmetric encryption</strong> is used <em>once</em> to safely exchange the symmetric key.</li>
<li><strong>Symmetric encryption</strong> is then used for all ongoing communication because it is significantly faster and more efficient.</li>
</ul>
<p>This is exactly how secure protocols (like TLS) establish encrypted sessions on the internet.</p>
<hr />
<h2>🌍 Real‑World Considerations: Trust and Identity</h2>
<p>In practice, there’s an additional challenge:</p>
<p><strong>How do you know the lock actually came from your friend and not an attacker?</strong></p>
<p>This is solved using:</p>
<ul>
<li><strong>Digital Signatures</strong> — proving authenticity</li>
<li><strong>Certificates</strong> — proving identity through trusted authorities</li>
<li><strong>Certificate Authorities (CAs)</strong> — entities that vouch for the legitimacy of public keys</li>
</ul>
<p>These mechanisms ensure that when you receive a public key, you can trust who it belongs to.</p>
<hr />
<h2>🧠 Key Takeaways</h2>
<ul>
<li>Hybrid cryptography combines the strengths of asymmetric and symmetric encryption.</li>
<li>Asymmetric encryption secures the key exchange.</li>
<li>Symmetric encryption secures the actual communication.</li>
<li>Digital signatures and certificates ensure you’re talking to the right person.</li>
</ul>
<p>This layered approach is what makes modern secure communication both <strong>fast</strong> and <strong>trustworthy</strong>.</p>
<hr />

