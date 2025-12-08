The security of RSA relies on the practical difficulty of factoring the product of two large prime numbers, the "factoring problem". RSA key pair is generated using 3 large positive integers 

<img width="888" height="341" alt="image" src="https://github.com/user-attachments/assets/199970f1-b34e-4988-98d6-12934b091965" />

(e, n) are public variables and make up the public key. d is the private key and is calculated using p and q. If we could somehow factorize n into p and q, we could then be able to calculate d and break RSA. However, factorizing a large number is very difficult and would take some unrealistic amount of time to do so, provided the two prime numbers are randomly chosen.

Introduction
In a recent analysis, it is found that an organization named JackFruit is using a deprecated cryptography library to generate their RSA keys. This library is known to implement RSA poorly. The two randomly selected prime numbers (p and q) are very close to one another, making it possible for an attacker to generate the private key from the public key using Fermat's Factorization method.

Below is an implementation of [Fermat's factorization algorithm](https://github.com/murtaza-u/zet/tree/main/20220808171808) in Python.

#!/usr/bin/python3
# gmpy2 is a C-coded Python extension module that supports
# multiple-precision arithmetic.
# pip install gmpy2
from gmpy2 import isqrt
from math import lcm

def factorize(n):
    # since even nos. are always divisible by 2, one of the factors will
    # always be 2
    if (n & 1) == 0:
        return (n/2, 2)

    # isqrt returns the integer square root of n
    a = isqrt(n)

    # if n is a perfect square the factors will be ( sqrt(n), sqrt(n) )
    if a * a == n:
        return a, a

    while True:
        a = a + 1
        bsq = a * a - n
        b = isqrt(bsq)
        if b * b == bsq:
            break

    return a + b, a - b
print(factorize(105327569))



I suggest using the [pycryptodome](https://pypi.org/project/pycryptodome/) Python library to answer the RSA-related questions below.

<hr />
<h2>Answer the questions below</h2>
<ul>
<li>How many services are running on the box?</li>
<p>CODE : nmap -sV -Pn -vvvv MACHINE_IP</p>
<p>Answer : 2</p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
<li></li>
<p></p>
<p></p>
</ul>

