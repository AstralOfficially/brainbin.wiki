The security of RSA relies on the practical difficulty of factoring the product of two large prime numbers, the "factoring problem". RSA key pair is generated using 3 large positive integers 

<img width="888" height="341" alt="image" src="https://github.com/user-attachments/assets/199970f1-b34e-4988-98d6-12934b091965" />

(e, n) are public variables and make up the public key. d is the private key and is calculated using p and q. If we could somehow factorize n into p and q, we could then be able to calculate d and break RSA. However, factorizing a large number is very difficult and would take some unrealistic amount of time to do so, provided the two prime numbers are randomly chosen.

Introduction
In a recent analysis, it is found that an organization named JackFruit is using a deprecated cryptography library to generate their RSA keys. This library is known to implement RSA poorly. The two randomly selected prime numbers (p and q) are very close to one another, making it possible for an attacker to generate the private key from the public key using Fermat's Factorization method.

Below is an implementation of [Fermat's factorization algorithm](https://github.com/murtaza-u/zet/tree/main/20220808171808) in Python.
```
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
```


I suggest using the [pycryptodome](https://pypi.org/project/pycryptodome/) Python library to answer the RSA-related questions below.

<hr />
<h2>Answer the questions below</h2>
<ul>
<li>How many services are running on the box?</li>
<p>CODE : nmap -sC -Pn -vvvv MACHINE_IP</p>
<p>Answer : 2</p>
<li>What is the name of the hidden directory on the web server? (without leading '/')</li>
<ul>
<li>Need to find the correct path to common.txt using another terminal window</li>
<li> Ensure you're using a valid wordlist path to avoid such issues.</li>
<li>command: gobuster dir -w /usr/share/wordlists/dirb/common.txt --url MACHINE_IP</li>
<li>So now we have /development as a result</li>
<p>Answer : development </p>
</ul>
<li>What is the length of the discovered RSA key? (in bits)</li>
<ul>
<li>take the MACHINE_IP/development and type it in your browser<li>
<li>Download the id_rsa.pub and make sure you know the directory where you save it to</li>
<li>Now open your terminal and type "ssh-keygen -l -f id_rsa.pub"</li>
<li><img width="1037" height="62" alt="image" src="https://github.com/user-attachments/assets/a35e1a14-e6c5-43b4-b563-9b7c3b3d9d44" /></li>
</ul>
<p>Answer : 4096</p>
<hr />
<p>Before doing the next set of questions, download files from https://github.com/kali-mx/RSA_breaker#<p>
<p>from the folder where you save the file run command "rm -rf ssh_private_key.pem" to generate private key<p>
<p>run command "python3 RSA_breaker.py"</p>
<p>Enter room IP: MACHINE_IP</p>
<p>It will give you all the answers<>
<hr />
<li>What are the last 10 digits of n? (where 'n' is the modulus for the public-private key pair)</li>
<p>
<img width="402" height="25" alt="image" src="https://github.com/user-attachments/assets/48f58ce9-54fa-4c3f-98ee-1484546061ed" />
</p>
<p>Answer : 1225222383</p>

<li>What is the numerical difference between p and q?</li>
<p>
<img width="287" height="23" alt="image" src="https://github.com/user-attachments/assets/b1b9c6de-ff99-48e3-b24c-b2dc3e3e604b" /></p>
<p>Answer : 1502</p>

<li>Generate the private key using p and q (take e = 65537)</li>
<p>Check the private key generated</p>

<li>What is the flag?</li>
<p>command : ssh -i ssh_private_key.pem root@MACHINE_IP</p>
<p>command : cat flag</p>
<p>
<img width="297" height="62" alt="image" src="https://github.com/user-attachments/assets/70cd82e9-fa0f-465d-bdd1-09af0aaa4c7f" />
</p>
<p>Answer : breakingRSAissuperfun20220809134031</p>

</ul>

<footer>Disclaimer: This material is intended for educational purposes only. The techniques demonstrated should not be used for any illegal activities. Always ensure you have permission before attempting any form of penetration testing or encryption breaking.</footer>
