## Reading System Configuration - GetUserCredentials Draft Guidance

### Introduction

The operation `getUserCredentials()` gives a Reading System the ability to fetch its username and password which it needs to login. For this to work the Service needs to assign a specific device (manufacturer and serial number) to a User. If that device requests the User credentials, the Service would return the username and password.

### Security

Security is critical as the User credentials should not be handed out to any Reading System, only to one of the Reading Systems which are assigned by the User. For that reason the credentials will be encrypted before sending to the Reading System. Only Reading System which are assigned to the User will be able to decrypt the credentials. Other devices will not be able to decrypt the credentials. The method used is asymmetric encryption, where the Reading System has the private key and the Service has the public key.

#### Public keys

The public keys are distributed by the manufacturers. They are linked to the private keys which are stored inside the Reading Systems. Services can request this key via the `publicKey` URL as specified in the `readingSystemList`. This URL takes one `GET/POST` parameter which is the serial number for the device. If no serial number is given, the public corporate key is returned.

For example, URLs may look like this:

    https://keys.domain.com/api/public-keys.php?serial=12345-67890
    https://keys.domain.com/api/public-keys.php

#### Private keys

The private keys are created and owned by the manufacturer. They are not shared with anyone and should be kept secret under all circumstances.

#### Encryption

Currently the only used encryption is "PCKS#1" with "RSAES-OAEP" padding. This is an asymmetric encryption which can encrypt a fixed amount of data. The maximum amount of text depends on the size of the used key. A key of 1024 bits can encrypt up to 86 bytes, 2048 can encrypt up to 214 bytes.

### Step by step

#### Step 1

The Reading System performs a `getUserCredentials()` request to the Service. This request holds the `readingSystemAttributes`. These attributes specify among other the manufacturer and serial number.

#### Step 2

The Service extracts the manufacturer name and serial number from the `getUserCredentials()` request. It looks up the manufacturer record from the centrally stored `dodp-reading-system-list.xml` (hint: cache these daily). The Service then requests the public key from the URL specified in this manufacturer record.
 
#### Step 3

The Service encrypts the username and the password with the public key. As a result the username and password are in binary format. Both encrypted username and encrypted password should be base64 encoded so they nicely can be placed inside the XML response.

#### Step 4

The Service creates the credentials response and stores the encrypted username and password as encoding in the correct place. The response is then send to the Reading System.

#### Step 5

The Reading System reads the username and password from the response. They are encrypted and base64 encoded. The Reading System will base64 decode the username and password. It reads the `encryptionScheme` to determine the used encryption. It will then try to decrypt the username and password with one of its private keys. It should first try its serial key, then its corporate key and lastly the example key.

#### Step 6

If successful, the Reading System uses this username and password to perform a logOn

### Examples
In these examples we use the following public/private key pair. We call this key "DAISY-example".

```
-----BEGIN PUBLIC KEY-----
MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCXmtTTvovu9keHY//4RFoCuBmh
1UdEnDGsOef3543eABZz4lqr5QNO0ktfRg5kwheqVwZJHshYZuZzfgFOxVD8YlG4
F7kvhkNaC2M0XGM2BuQBgqrkOMB0EmhqBROP6tAQ4DLfTAm8FAo/rryrRoAejwxq
A8ZHdCZuINXTJluGcQIDAQAB
-----END PUBLIC KEY-----
```

```
-----BEGIN RSA PRIVATE KEY-----
MIICXAIBAAKBgQCXmtTTvovu9keHY//4RFoCuBmh1UdEnDGsOef3543eABZz4lqr
5QNO0ktfRg5kwheqVwZJHshYZuZzfgFOxVD8YlG4F7kvhkNaC2M0XGM2BuQBgqrk
OMB0EmhqBROP6tAQ4DLfTAm8FAo/rryrRoAejwxqA8ZHdCZuINXTJluGcQIDAQAB
AoGADGbE/CE9LyoEReX/PV7SAiDvL9bTgqBIS+9cs2HEsCFPtOESS7drItp/Aeco
LEPYTb3arMaQ2vJn7ZCkKL5pVmuzEvFXjO3vY0283U1xUdoevL/2yyHAM3l2dYbp
bvsPrWZhoa06mqcmN1d4XPKnLLrJzYOWDvlW7IXop6Y4EvECQQDJwHpY+bao5lE+
S7I3FnAzu6jUYA2VCTWDJVilX8sc/3OhONFlfAuv4gC2Yh+M4n8JhDZaKJ5q4Dbd
50jzSPJ9AkEAwF5/YneLUldjYZfpj/8dDBkSZ1qwB5kBpM0q/8UPassBVP00A3pa
4PCvxqhcsDPhnM9KX8N0D1f8fIM2vAoSBQJADW5l9sRxF591qysI60fwIlGM9M6M
OO7LBDcZRrEw6XZMMWCB+Dqg4I2wNHQl25A8mtqVb70ihsT0giNipOenVQJBALyp
cOEPQPJGhk8mf4gbuU8uH6CBjnZFFxmbpfomN9KSugGyOhrXGt3U728zm4Orvi7e
FaEJvX922Ub8IOgWMEkCQDAUHoY4SEZQPI9PpQrcJP87J4x3+8CfWni6SAWkuKUU
BsDoI6qtrBbVvkxx/wzv/i28scwKCj4enQkFbDWjPxg=
-----END RSA PRIVATE KEY-----
```

We will now describe the scenario where the device for a User requests the username and password. The username is "john.doe" and the password is "super-secret"

#### Example: The unencrypted response

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns1="http://www.daisy.org/ns/daisy-online/">
  <soapenv:Body>
    <credentials xmlns="http://www.daisy.org/ns/daisy-online/" >
      <username>john.doe</username>
      <password>super-secret</password>
    </credentials>
  </soapenv:Body>
</soapenv:Envelope>
```

#### Example: The encrypted response

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
  <soapenv:Body>
    <credentials xmlns="http://www.daisy.org/ns/daisy-online/" encryptionScheme="RSAES-OAEP">
      <username>kxUCZwu/1o2pzuiK2VQfQG46+Rd7uwbP2+BD7nuvps7TcFk1H3JkIo3        /wjINaABEK/r9lqY8uozh44PuyRvI0LcqxI2BvYKtWsI2CsU2pojOZJJmq5yYP4xo        Oq8Y6SdMTSAtNCWIlLhKJwaMUyi9KlnnG3nl8cDTK8uQrbPI078=</username>
      <password>C9vtkOagK3hS82W95bzvjKLSmvsV3N2vafqKp6mayPKqG+fCXRuT9d6        qiAVv0LIuQN9k9idFc/nFAjYW3orEeTT7hU+iQmH1Az8UpqMHN54r0LjRaIVl8RyU        KZcQpbMY4MTYGmSigZWrGe2RT4+puJDs2XCKx7AiVYJDkk3AS3Y=</password>
    </credentials>
  </soapenv:Body>
</soapenv:Envelope>
```

### Command line encryption (Linux + openssl)

#### Private key generation 
You can generate a 2048 bit RSA key with:

```
openssl genrsa -out private.pem 2048
```

WARNING: keep this key in a safe place and do not lose it.

#### Public key generation
You can extract the public key from the private key with:

```
openssl rsa -in private.pem -pubout > public.pem
```

The "public.pem" file now holds the public key. This file may freely be distributed.

#### Encrypt a password
```
echo -n "super-secret" | openssl rsautl -encrypt -oaep -pubin -inkey public.pem | base64 > encrypted.txt
```

#### Decrypt an encrypted password
```
cat encrypted.txt | base64 -d | openssl rsautl -decrypt -oaep -inkey private.pem
```

### Example PHP code
The samples below should add more checks if the encryption succeeds and/or fails. It is very important that encryption function do such things to prevent any leak of unencrypted content. It should also be noted that the code should really try to generate usable soap faults. (like "manufacturer not found", "serial not located", "encryption failed", etc). And not just throw a "500" HTTP error.

#### Example: Service (library) code

```php
<?
/* --- LIBRARY CODE --- */
/* In this example we use the default username and password */
$username = "default";
$password = "default";

/* Get the example public key
 * NOTE: in production the Service should check the "manufacturer" field use the correct key */
$key = openssl_pkey_get_public("file:///etc/ssl/DAISY-example.public.key");
if ($key) {
	openssl_public_encrypt($username, $username_crypted, $key, OPENSSL_PKCS1_OAEP_PADDING);
	$username_crypted = base64_encode($username_crypted);
	openssl_public_encrypt($password, $password_crypted, $key, OPENSSL_PKCS1_OAEP_PADDING);
	$password_crypted = base64_encode($password_crypted);
}
?>
```

#### Example: Reading System code

```php
<?
/* --- READING SYSTEM CODE --- */
/* Perform the getUserCredentials() API call and read the encrypted and base64 encoded username and password */
$credentials = $daisy->getUserCredentials();
if ($credentials && $credentials['username'] && $credentials['password']) {
	/* We use the example key for now */
	$key = openssl_pkey_get_private("file:///etc/ssl/DAISY-example.private.key");
	if ($key) {
		$credentials['username'] = base64_decode($credentials['username']);
		openssl_private_decrypt($credentials['username'], $username, $key, OPENSSL_PKCS1_OAEP_PADDING);
		$credentials['password'] = base64_decode($credentials['password']);
		openssl_private_decrypt($credentials['password'], $password, $key, OPENSSL_PKCS1_OAEP_PADDING);
	}
}
?>
```

### Some notes
* The key exchanges should be performed over https. This prevents a man in the middle attack which allows a malignant party injecting a fake key.
* It is likely not less safe to use the public corporate key. As only devices of that manufacturer have knowledge of that key.
* The Service may choose to use the example key to encrypt the credentials. This should be handled by all Reading Systems. It should be noted that this is not secure, but it can help during implementation and other circumstances.
* The "PCKS#1" with "RSAES-OAEP" padding can only encrypt a limited amount of text. It depends on the amount of bits in the public/private key. For this reason a minimum length key length of 1024 is required. This allows for usernames and password up to 86 characters.
