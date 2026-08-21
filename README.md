
<h1 align="center">
  <br>
  <a href="https://github.com/s0md3v/Hash-Buster"><img src="https://image.ibb.co/bSwkMe/bitmap.png" alt="Hash Buster"></a>
  <br>
  Hash Buster
  <br>
</h1>

<h4 align="center">Why crack hashes when you can bust them?</h4>

<p align="center">
  <a href="https://github.com/s0md3v/Hash-Buster/releases">
    <img src="https://img.shields.io/github/release/s0md3v/Hash-Buster.svg">
  </a>
  <a href="https://github.com/s0md3v/Hash-Buster/issues?q=is%3Aissue+is%3Aclosed">
      <img src="https://img.shields.io/github/issues-closed-raw/s0md3v/Hash-Buster.svg">
  </a>
</p>

![demo](https://image.ibb.co/fnXWBe/Screenshot_2018_09_20_14_02_05.png)

## Features
- Automatic hash type identification
- Supports MD5, NTLM, SHA1, SHA256, SHA384, SHA512
- Can extract & crack hashes from a file
- Can find hashes from a directory, recursively
- Multi-threading

## Insallation & Usage
> **Note:** Hash Buster isn't compatible with python2, run it with python3 instead.
> Also, Hash-Buster uses some APIs for hash lookups, check the source code if you are paranoid.

Hash-Buster can be run directly from the python script but I highly suggest you to install it with `make install`

After the installation, you will be able to access it with `buster` command.

### Cracking a single hash

You don't need to specify the hash type. Hash Buster will identify and *crack* it under 3 seconds.

**Usage:** `buster -s <hash>`

> **NTLM:** NTLM hashes are 32 characters long, exactly like MD5, so they can't be told apart automatically. For any 32-char hash, Hash Buster looks it up as **both** MD5 and NTLM and reports both results:
> ```
> [!] Hash function : MD5 / NTLM
> MD5 : (not found)
> NTLM : password
> ```
> You can also force a single type with `-T` (md5, ntlm, sha1, sha256, sha384, sha512):
> `buster -s <hash> -T ntlm`

### Finding hashes from a directory

Yep, just specify a directory and Hash Buster will go through all the files and directories present in it, looking for hashes.

**Usage:** `buster -d /root/Documents`
### Cracking hashes from a file

Hash Buster can find your hashes even if they are stored in a file like this
```
simple@gmail.com:21232f297a57a5a743894a0e4a801fc3
{"json@gmail.com":"d033e22ae348aeb5660fc2140aec35850c4da997"}
surrondedbytext8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918surrondedbytext
```

**Usage:** `buster -f /root/hashes.txt`

### Specifiying number of threads

Multi-threading can incredibly minimize the overall speed when you have a lot of hashes to crack by making requests in parallel.

`buster -f /root/hashes.txt -t 10`

### License
Hash-Buster is licensed under [MIT License](https://github.com/s0md3v/Hash-Buster/blob/master/LICENSE).
