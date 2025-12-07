<h1><strong>🔐 Cryptography Basics</strong></h1>
<p>A foundational overview of cryptographic concepts used in cybersecurity, networking, and secure communications.</p>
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

