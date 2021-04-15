## Project 4 Solution

### Public key cryptography


```
openssl speed rsa
```
Are signatures or verifications faster?  Why?
 
Yes, signature verification is faster. As it’s showing verification in 10s.

![image1](image1.png)


#### RSA

```
$ openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048

```

![image2](image2.png)


	$ cat private_key.pem

I got this:

	-----BEGIN PRIVATE KEY-----
	MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQDf6MAGhbz69Mgd
	uFLCWTe7TvLqq8TWUumX4KRQrDHuaEthFE/d3JZpzttrHRB74RhJPMhUvyP94cXq
	xMvhMyl9JMn9c0+8zIDdX7613NMG6Cc3pCAYVjK7nuiLMS/y5eX1p1m2PH+g3P5a
	EuE6InfFGvGiSS4MEXsjSyJ6hXBcjgFOuj/toBDDtdcsxxP+jhSSU1un8vqfFzVt
	wQfLKqO0m89RDVYYX1EFkbQMZ9l0dVtnieBgHPG3f2DooFuoZ12o95YL7zyRk5Vq
	b9zV7bUqOvYd7THE/JK5LnXK9Iw7loq2Jir+YS/3QEYkHyHJzq5nCHZfaA9hLKVS
	2iriS7abAgMBAAECggEAPC6kBlzF+bH3Y72aSPCQAUFsG1VF19F7Rb40jBZsaUcR
	E6vQ97IFn7Tg1v594r4SuASlV9n0Q5X+i2aP4hzNRvyvafcndHiHHnlQmjMbaVzW
	xabQlZn9kt5YZKk42RGf6JItk8TZDRS5LN6sOOLwzEK8tcDzpnzAWzEjuEjLdaSY
	0mKLMcXRHF7z1+zoM7PWK2QZJ9gSsOl67B5wprUOC/1fGFEI72Oui2Up+p3SiZ0V
	PJHE8OMz4wPwWZat0sk0sZE+9fDl6yhdSGBh4bDf3vf2fnFZw/JE3EMtkzwRLzj0
	ylnA2TjQUhObxdGWefoEj0VpwrbCqE91gxqWx8H1CQKBgQDxT14u43AaZTMcP/Pk
	cKtMRKLZZGiUDbFzykjmWQxiDyT0j18I1fWYraG7Bl7CkTWVvTubBTy1FVAqJ44P
	aLagATeUt0isLxehO/W7Twt4JmdlHk9MIpTdOErQwjDxI2ZCZLmr9Kj4uJFE+/gE
	VU1b9GLmkvoXebuK/22/qPwwHwKBgQDtijQIuOdbW1O2a+9OLlwE5y8Rw6G7pQ7o
	wLvMydvM31uiAmx+DihZ74HKyFS7VmonGZmS6I6FS7NfTu2nbClBsQXjFaqXed0h
	S8QddOF9LkPxozQI/TFUPY6VwQT/oUqheVaXjjytRP3zST1GERs4LrDEKMtPEofZ
	g8YIC5B6BQKBgQCm6SIZRqIc79DpgmbdpP0ndPY7blNTzSDoGYxRIFkLXrROIPk4
	MF5/a+JJbf+Pj0dEOq8G7Blwm7xmXBPMHr7rb8wVJq2yw6QRl1rCY8toIRA1hkCN
	RgI3/h7pxNh7guPRmsA+660Q1QFOeQa1YJdwulrKZ/Fq2X3aiBFOl8FQOwKBgEKN
	qEqRU/Eaw3enAiOLhaiyBVQa1eO3OVgpN/UG0ZizM/9OYotm+BNKsbjZLDRY3+EY
	oRiyI8xhC162xItWGLEZIicf2O4b7ML5cXc3Wj4yikLXkSq7leieXqbCr93XmQto
	7cQEzCdX3zcc3BgXjuLM4iXzsBL1hC6DZya15sLpAoGASv4FEsPoCR6HtMuHR/AX
	OsY29IuQTk28UOs+gkJzBJbun2LsyQ5ChlzshttFfdYqEvMou6JKx5U34P0ewNrj
	ygDKYd+9r+1+hWh7NtHM2pMsXX+MEMHJRVzOIzGNNbmnLn222GL6gnVnvqUnD/Pp
	66cRP2Bhlrvc9MCkZxB14pc=
	-----END PRIVATE KEY-----


***

The base64 encoding of the sentence "Salt lamps taste delicious."

```
U2FsdCBsYW1wcyB0YXN0ZSBkZWxpY2lvdXMu
```


***

This command:

	$ ssh-keygen


![image3](image3.png)




```
$ openssl rsa -pubout -in private_key.pem -out public_key.pem

```


![image4](image4.png)



For me, the resulting file `public_key.pem` is the following:

	-----BEGIN PUBLIC KEY-----
	MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA3+jABoW8+vTIHbhSwlk3
	u07y6qvE1lLpl+CkUKwx7mhLYRRP3dyWac7bax0Qe+EYSTzIVL8j/eHF6sTL4TMp
	fSTJ/XNPvMyA3V++tdzTBugnN6QgGFYyu57oizEv8uXl9adZtjx/oNz+WhLhOiJ3
	xRrxokkuDBF7I0sieoVwXI4BTro/7aAQw7XXLMcT/o4UklNbp/L6nxc1bcEHyyqj
	tJvPUQ1WGF9RBZG0DGfZdHVbZ4ngYBzxt39g6KBbqGddqPeWC+88kZOVam/c1e21
	Kjr2He0xxPySuS51yvSMO5aKtiYq/mEv90BGJB8hyc6uZwh2X2gPYSylUtoq4ku2
	mwIDAQAB
	-----END PUBLIC KEY-----



```
$ openssl rsa -text -pubin -in public_key.pem

```


![image5](image5.png)



Here is the resulting output:

	Public-Key: (2048 bit)
	Modulus:
		00:df:e8:c0:06:85:bc:fa:f4:c8:1d:b8:52:c2:59:
		37:bb:4e:f2:ea:ab:c4:d6:52:e9:97:e0:a4:50:ac:
		31:ee:68:4b:61:14:4f:dd:dc:96:69:ce:db:6b:1d:
		10:7b:e1:18:49:3c:c8:54:bf:23:fd:e1:c5:ea:c4:
		cb:e1:33:29:7d:24:c9:fd:73:4f:bc:cc:80:dd:5f:
		be:b5:dc:d3:06:e8:27:37:a4:20:18:56:32:bb:9e:
		e8:8b:31:2f:f2:e5:e5:f5:a7:59:b6:3c:7f:a0:dc:
		fe:5a:12:e1:3a:22:77:c5:1a:f1:a2:49:2e:0c:11:
		7b:23:4b:22:7a:85:70:5c:8e:01:4e:ba:3f:ed:a0:
		10:c3:b5:d7:2c:c7:13:fe:8e:14:92:53:5b:a7:f2:
		fa:9f:17:35:6d:c1:07:cb:2a:a3:b4:9b:cf:51:0d:
		56:18:5f:51:05:91:b4:0c:67:d9:74:75:5b:67:89:
		e0:60:1c:f1:b7:7f:60:e8:a0:5b:a8:67:5d:a8:f7:
		96:0b:ef:3c:91:93:95:6a:6f:dc:d5:ed:b5:2a:3a:
		f6:1d:ed:31:c4:fc:92:b9:2e:75:ca:f4:8c:3b:96:
		8a:b6:26:2a:fe:61:2f:f7:40:46:24:1f:21:c9:ce:
		ae:67:08:76:5f:68:0f:61:2c:a5:52:da:2a:e2:4b:
		b6:9b
	Exponent: 65537 (0x10001)
	writing RSA key
	-----BEGIN PUBLIC KEY-----
	MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA3+jABoW8+vTIHbhSwlk3
	u07y6qvE1lLpl+CkUKwx7mhLYRRP3dyWac7bax0Qe+EYSTzIVL8j/eHF6sTL4TMp
	fSTJ/XNPvMyA3V++tdzTBugnN6QgGFYyu57oizEv8uXl9adZtjx/oNz+WhLhOiJ3
	xRrxokkuDBF7I0sieoVwXI4BTro/7aAQw7XXLMcT/o4UklNbp/L6nxc1bcEHyyqj
	tJvPUQ1WGF9RBZG0DGfZdHVbZ4ngYBzxt39g6KBbqGddqPeWC+88kZOVam/c1e21
	Kjr2He0xxPySuS51yvSMO5aKtiYq/mEv90BGJB8hyc6uZwh2X2gPYSylUtoq4ku2
	mwIDAQAB
	-----END PUBLIC KEY-----



Modulus:

	$ openssl rsa -noout -modulus -in private_key.pem
	Modulus=A798A3B574226488185978AE3E9EC88AFEB88A5421DE672C197FE554D2469383


```
75805936343887049062982124437870054380584533395114860137673278185215183197059
```
Factors:
```
Didn't get yet
```


	$ openssl rsa -text -in private_key.pem

Here is the output:

	Private-Key: (2048 bit)
	modulus:
		00:df:e8:c0:06:85:bc:fa:f4:c8:1d:b8:52:c2:59:
		37:bb:4e:f2:ea:ab:c4:d6:52:e9:97:e0:a4:50:ac:
		31:ee:68:4b:61:14:4f:dd:dc:96:69:ce:db:6b:1d:
		10:7b:e1:18:49:3c:c8:54:bf:23:fd:e1:c5:ea:c4:
		cb:e1:33:29:7d:24:c9:fd:73:4f:bc:cc:80:dd:5f:
		be:b5:dc:d3:06:e8:27:37:a4:20:18:56:32:bb:9e:
		e8:8b:31:2f:f2:e5:e5:f5:a7:59:b6:3c:7f:a0:dc:
		fe:5a:12:e1:3a:22:77:c5:1a:f1:a2:49:2e:0c:11:
		7b:23:4b:22:7a:85:70:5c:8e:01:4e:ba:3f:ed:a0:
		10:c3:b5:d7:2c:c7:13:fe:8e:14:92:53:5b:a7:f2:
		fa:9f:17:35:6d:c1:07:cb:2a:a3:b4:9b:cf:51:0d:
		56:18:5f:51:05:91:b4:0c:67:d9:74:75:5b:67:89:
		e0:60:1c:f1:b7:7f:60:e8:a0:5b:a8:67:5d:a8:f7:
		96:0b:ef:3c:91:93:95:6a:6f:dc:d5:ed:b5:2a:3a:
		f6:1d:ed:31:c4:fc:92:b9:2e:75:ca:f4:8c:3b:96:
		8a:b6:26:2a:fe:61:2f:f7:40:46:24:1f:21:c9:ce:
		ae:67:08:76:5f:68:0f:61:2c:a5:52:da:2a:e2:4b:
		b6:9b

	publicExponent: 65537 (0x10001)
	privateExponent:
		3c:2e:a4:06:5c:c5:f9:b1:f7:63:bd:9a:48:f0:90:
		01:41:6c:1b:55:45:d7:d1:7b:45:be:34:8c:16:6c:
		69:47:11:13:ab:d0:f7:b2:05:9f:b4:e0:d6:fe:7d:
		e2:be:12:b8:04:a5:57:d9:f4:43:95:fe:8b:66:8f:
		e2:1c:cd:46:fc:af:69:f7:27:74:78:87:1e:79:50:
		9a:33:1b:69:5c:d6:c5:a6:d0:95:99:fd:92:de:58:
		64:a9:38:d9:11:9f:e8:92:2d:93:c4:d9:0d:14:b9:
		2c:de:ac:38:e2:f0:cc:42:bc:b5:c0:f3:a6:7c:c0:
		5b:31:23:b8:48:cb:75:a4:98:d2:62:8b:31:c5:d1:
		1c:5e:f3:d7:ec:e8:33:b3:d6:2b:64:19:27:d8:12:
		b0:e9:7a:ec:1e:70:a6:b5:0e:0b:fd:5f:18:51:08:
		ef:63:ae:8b:65:29:fa:9d:d2:89:9d:15:3c:91:c4:
		f0:e3:33:e3:03:f0:59:96:ad:d2:c9:34:b1:91:3e:
		f5:f0:e5:eb:28:5d:48:60:61:e1:b0:df:de:f7:f6:
		7e:71:59:c3:f2:44:dc:43:2d:93:3c:11:2f:38:f4:
		ca:59:c0:d9:38:d0:52:13:9b:c5:d1:96:79:fa:04:
		8f:45:69:c2:b6:c2:a8:4f:75:83:1a:96:c7:c1:f5:
		09
	prime1:
		00:f1:4f:5e:2e:e3:70:1a:65:33:1c:3f:f3:e4:70:
		ab:4c:44:a2:d9:64:68:94:0d:b1:73:ca:48:e6:59:
		0c:62:0f:24:f4:8f:5f:08:d5:f5:98:ad:a1:bb:06:
		5e:c2:91:35:95:bd:3b:9b:05:3c:b5:15:50:2a:27:
		8e:0f:68:b6:a0:01:37:94:b7:48:ac:2f:17:a1:3b:
		f5:bb:4f:0b:78:26:67:65:1e:4f:4c:22:94:dd:38:
		4a:d0:c2:30:f1:23:66:42:64:b9:ab:f4:a8:f8:b8:
		91:44:fb:f8:04:55:4d:5b:f4:62:e6:92:fa:17:79:
		bb:8a:ff:6d:bf:a8:fc:30:1f
	prime2:
		00:ed:8a:34:08:b8:e7:5b:5b:53:b6:6b:ef:4e:2e:
		5c:04:e7:2f:11:c3:a1:bb:a5:0e:e8:c0:bb:cc:c9:
		db:cc:df:5b:a2:02:6c:7e:0e:28:59:ef:81:ca:c8:
		54:bb:56:6a:27:19:99:92:e8:8e:85:4b:b3:5f:4e:
		ed:a7:6c:29:41:b1:05:e3:15:aa:97:79:dd:21:4b:
		c4:1d:74:e1:7d:2e:43:f1:a3:34:08:fd:31:54:3d:
		8e:95:c1:04:ff:a1:4a:a1:79:56:97:8e:3c:ad:44:
		fd:f3:49:3d:46:11:1b:38:2e:b0:c4:28:cb:4f:12:
		87:d9:83:c6:08:0b:90:7a:05
	exponent1:
		00:a6:e9:22:19:46:a2:1c:ef:d0:e9:82:66:dd:a4:
		fd:27:74:f6:3b:6e:53:53:cd:20:e8:19:8c:51:20:
		59:0b:5e:b4:4e:20:f9:38:30:5e:7f:6b:e2:49:6d:
		ff:8f:8f:47:44:3a:af:06:ec:19:70:9b:bc:66:5c:
		13:cc:1e:be:eb:6f:cc:15:26:ad:b2:c3:a4:11:97:
		5a:c2:63:cb:68:21:10:35:86:40:8d:46:02:37:fe:
		1e:e9:c4:d8:7b:82:e3:d1:9a:c0:3e:eb:ad:10:d5:
		01:4e:79:06:b5:60:97:70:ba:5a:ca:67:f1:6a:d9:
		7d:da:88:11:4e:97:c1:50:3b
	exponent2:
		42:8d:a8:4a:91:53:f1:1a:c3:77:a7:02:23:8b:85:
		a8:b2:05:54:1a:d5:e3:b7:39:58:29:37:f5:06:d1:
		98:b3:33:ff:4e:62:8b:66:f8:13:4a:b1:b8:d9:2c:
		34:58:df:e1:18:a1:18:b2:23:cc:61:0b:5e:b6:c4:
		8b:56:18:b1:19:22:27:1f:d8:ee:1b:ec:c2:f9:71:
		77:37:5a:3e:32:8a:42:d7:91:2a:bb:95:e8:9e:5e:
		a6:c2:af:dd:d7:99:0b:68:ed:c4:04:cc:27:57:df:
		37:1c:dc:18:17:8e:e2:cc:e2:25:f3:b0:12:f5:84:
		2e:83:67:26:b5:e6:c2:e9
	coefficient:
		4a:fe:05:12:c3:e8:09:1e:87:b4:cb:87:47:f0:17:
		3a:c6:36:f4:8b:90:4e:4d:bc:50:eb:3e:82:42:73:
		04:96:ee:9f:62:ec:c9:0e:42:86:5c:ec:86:db:45:
		7d:d6:2a:12:f3:28:bb:a2:4a:c7:95:37:e0:fd:1e:
		c0:da:e3:ca:00:ca:61:df:bd:af:ed:7e:85:68:7b:
		36:d1:cc:da:93:2c:5d:7f:8c:10:c1:c9:45:5c:ce:
		23:31:8d:35:b9:a7:2e:7d:b6:d8:62:fa:82:75:67:
		be:a5:27:0f:f3:e9:eb:a7:11:3f:60:61:96:bb:dc:
		f4:c0:a4:67:10:75:e2:97
	writing RSA key
	-----BEGIN RSA PRIVATE KEY-----
	MIIEowIBAAKCAQEA3+jABoW8+vTIHbhSwlk3u07y6qvE1lLpl+CkUKwx7mhLYRRP
	3dyWac7bax0Qe+EYSTzIVL8j/eHF6sTL4TMpfSTJ/XNPvMyA3V++tdzTBugnN6Qg
	GFYyu57oizEv8uXl9adZtjx/oNz+WhLhOiJ3xRrxokkuDBF7I0sieoVwXI4BTro/
	7aAQw7XXLMcT/o4UklNbp/L6nxc1bcEHyyqjtJvPUQ1WGF9RBZG0DGfZdHVbZ4ng
	YBzxt39g6KBbqGddqPeWC+88kZOVam/c1e21Kjr2He0xxPySuS51yvSMO5aKtiYq
	/mEv90BGJB8hyc6uZwh2X2gPYSylUtoq4ku2mwIDAQABAoIBADwupAZcxfmx92O9
	mkjwkAFBbBtVRdfRe0W+NIwWbGlHEROr0PeyBZ+04Nb+feK+ErgEpVfZ9EOV/otm
	j+IczUb8r2n3J3R4hx55UJozG2lc1sWm0JWZ/ZLeWGSpONkRn+iSLZPE2Q0UuSze
	rDji8MxCvLXA86Z8wFsxI7hIy3WkmNJiizHF0Rxe89fs6DOz1itkGSfYErDpeuwe
	cKa1Dgv9XxhRCO9jrotlKfqd0omdFTyRxPDjM+MD8FmWrdLJNLGRPvXw5esoXUhg
	YeGw39739n5xWcPyRNxDLZM8ES849MpZwNk40FITm8XRlnn6BI9FacK2wqhPdYMa
	lsfB9QkCgYEA8U9eLuNwGmUzHD/z5HCrTESi2WRolA2xc8pI5lkMYg8k9I9fCNX1
	mK2huwZewpE1lb07mwU8tRVQKieOD2i2oAE3lLdIrC8XoTv1u08LeCZnZR5PTCKU
	3ThK0MIw8SNmQmS5q/So+LiRRPv4BFVNW/Ri5pL6F3m7iv9tv6j8MB8CgYEA7Yo0
	CLjnW1tTtmvvTi5cBOcvEcOhu6UO6MC7zMnbzN9bogJsfg4oWe+ByshUu1ZqJxmZ
	kuiOhUuzX07tp2wpQbEF4xWql3ndIUvEHXThfS5D8aM0CP0xVD2OlcEE/6FKoXlW
	l448rUT980k9RhEbOC6wxCjLTxKH2YPGCAuQegUCgYEApukiGUaiHO/Q6YJm3aT9
	J3T2O25TU80g6BmMUSBZC160TiD5ODBef2viSW3/j49HRDqvBuwZcJu8ZlwTzB6+
	62/MFSatssOkEZdawmPLaCEQNYZAjUYCN/4e6cTYe4Lj0ZrAPuutENUBTnkGtWCX
	cLpaymfxatl92ogRTpfBUDsCgYBCjahKkVPxGsN3pwIji4WosgVUGtXjtzlYKTf1
	BtGYszP/TmKLZvgTSrG42Sw0WN/hGKEYsiPMYQtetsSLVhixGSInH9juG+zC+XF3
	N1o+MopC15Equ5Xonl6mwq/d15kLaO3EBMwnV983HNwYF47izOIl87AS9YQug2cm
	tebC6QKBgEr+BRLD6Akeh7TLh0fwFzrGNvSLkE5NvFDrPoJCcwSW7p9i7MkOQoZc
	7IbbRX3WKhLzKLuiSseVN+D9HsDa48oAymHfva/tfoVoezbRzNqTLF1/jBDByUVc
	ziMxjTW5py59tthi+oJ1Z76lJw/z6eunET9gYZa73PTApGcQdeKX
	-----END RSA PRIVATE KEY-----


The private key file contains the following data fields:
```
RSA Encryption Algorithm
C = M^e mod N
	Where, C -> Cipher text
		M -> message to be encrypted
		e -> Exponent also called public key
		N -> A large number
RSA Decryption Algorithm
M = C^d mod N
	Where, M -> Decrypted Message
		C -> Cipher text to be decrypted
		d -> Exponent also called private key
```
1. modulus
> It is the value of N, which we used for taking mod in RSA encryption as well as in decryption. Basically, N is a large number having only two prime factors. These prime factors are also very large, which make this algorithm difficult to break.

> **N = p.q (where p and q are two large prime numbers)**
2. public exponent
> Public exponent also called `public key`, denoted as e in above formula. Messages are encrypted using a public key.
3. private exponent
> Private exponent also called `private key`, denoted as d in above formula. Messages are decrypted using a private key.
4. prime1
> This is the one prime factor of N. Denoted by p in above formula.
5. prime2
> This is another prime factor of N. Denoted by q in above formula.
6. exponent1
> In Chinese remainder theorem, we have calculated `dp` and `dq`.

> `Dp = d mod p-1`

> `Dq = d mod q-1`

> Here, `exponent1` is also called `Dp`.

7. exponent2
> Dq is the exponent2 used in CRT.
8. coefficient
> `Cp = Inv(q) mod p`

> This `Cp` is also called coefficient.




### prime1
```
169453666355508766662557788328530573700779897371946560654439279953420604717885457902288733855263778544173477775859160285709367848522195220582161528893566804522182865777029591201207858209002938982111480965474680488308174757336202667470353446367184290178252957143522358934027267308583345792413796912681413521439
```


![image6](image6.png)



### prime2
```
166806159861225901272542005168168865271480662771220454487170206485115782262326682962930135618115426342409315727319767515605918084205793967840380365914164770947964240850533472308568106907087161288353011505384832282296966156823881442833309696330507803341323602207434086354728655507177017907521757476056460196357
```


![image7](image7.png)



### prime1 x prime2
```
28265915359167832388768179680605542179288184824351955074767301444966318814164300062383625537221963240969645820551863916818217073731623590675679664960878134443601949567894458152593652120438681350308021923699395157164394652568248341854209082610816523018632091039216888690249365624542486710293971956560288769084758529045951363291946407442335401671350955181119912914667373274039711914085759417351075022739799030869298976271315369893567696625320816194688259409498911105225323910233327095798078228208176579738830607725568303558142260977899553028036138644177742450784468047534785607072500733616590853917197518768760769197723
```

### modulus
```
28265915359167832388768179680605542179288184824351955074767301444966318814164300062383625537221963240969645820551863916818217073731623590675679664960878134443601949567894458152593652120438681350308021923699395157164394652568248341854209082610816523018632091039216888690249365624542486710293971956560288769084758529045951363291946407442335401671350955181119912914667373274039711914085759417351075022739799030869298976271315369893567696625320816194688259409498911105225323910233327095798078228208176579738830607725568303558142260977899553028036138644177742450784468047534785607072500733616590853917197518768760769197723
```


![image8](image8.png)



#### Elliptic curve version


```

$ openssl ecparam -name prime256v1 -genkey -noout -out eckey.pem

```

```
$ cat eckey.pem
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIJmIFXAiHAK84SajbPeeQ33dJyhGJS0FE4muQ1V1nQxfoAoGCCqGSM49
AwEHoUQDQgAE33Xrbx0Ur8g56vgh49GTXQ65nkrE0ovfNKYN95oUp4jJg/6PoZxW
WaLUZmXfpMa5cjwiu3JZEA5/IlibGxKAmA==
-----END EC PRIVATE KEY-----

```

As we can see the EC key is shorter than the RSA key.


The decoded version of the key looks like this:

	$ openssl ec -text -in eckey.pem
	read EC key
	Private-Key: (256 bit)
	priv:
		99:88:15:70:22:1c:02:bc:e1:26:a3:6c:f7:9e:43:
		7d:dd:27:28:46:25:2d:05:13:89:ae:43:55:75:9d:
		0c:5f
	pub:
		04:df:75:eb:6f:1d:14:af:c8:39:ea:f8:21:e3:d1:
		93:5d:0e:b9:9e:4a:c4:d2:8b:df:34:a6:0d:f7:9a:
		14:a7:88:c9:83:fe:8f:a1:9c:56:59:a2:d4:66:65:
		df:a4:c6:b9:72:3c:22:bb:72:59:10:0e:7f:22:58:
		9b:1b:12:80:98
	ASN1 OID: prime256v1
	NIST CURVE: P-256
	writing EC key
	-----BEGIN EC PRIVATE KEY-----
	MHcCAQEEIJmIFXAiHAK84SajbPeeQ33dJyhGJS0FE4muQ1V1nQxfoAoGCCqGSM49
	AwEHoUQDQgAE33Xrbx0Ur8g56vgh49GTXQ65nkrE0ovfNKYN95oUp4jJg/6PoZxW
	WaLUZmXfpMa5cjwiu3JZEA5/IlibGxKAmA==
	-----END EC PRIVATE KEY-----


#### Put it into practice...


<img src="tt.png" alt="Drawing" style="width: 500px;"/>

