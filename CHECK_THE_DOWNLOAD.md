# Check the download before you open it

Whoever can change what you download (the site, the network, a copy found
elsewhere) can give you a Zbelthas that looks right and steals your wallet.
These steps find it out before anything of it runs. They take two minutes.

Read them on our page on GitHub, `https://github.com/zbelthas`, and write that
address yourself: whoever changed a download can have changed the copy of these
steps that came with it.

## If you already have a Zbelthas

Put the new file and the three small ones with the same name into one folder,
then ask the Zbelthas you have about the big one:

```bash
zbelthas check Zbelthas-1.1.0-linux-x86_64.tar.xz
```

With an AppImage: `./Zbelthas-1.0.0-x86_64.AppImage check Zbelthas-1.1.0-x86_64.AppImage`.

It says which Zbelthas it is, or `Do not open it`. It knows the key by itself,
checks both signatures, and also refuses a Zbelthas of ours that is older than
the one you have. It cannot know whether there is a newer one: step 4 below.

It knows one key. If we ever have to use another one, it will refuse a true
Zbelthas too: we will say so in both places where we publish the fingerprint,
and you check that one with the steps below.

## If this is your first Zbelthas

Put into one folder, and open a terminal there:

- the file, for example `Zbelthas-1.0.0-linux-x86_64.tar.xz`
- the three small ones with the same name, which end in `.sum`,
  `.sum.ed25519` and `.sum.mldsa87`
- `zbelthas-release-key-1.pem` and `zbelthas-release-key-2.pem`

Give the commands one at a time, and read each answer before you go on. **If one
is not what is written here, stop, and do not open the file.**

First the name of the file you downloaded, in the place of this one:

```bash
F=Zbelthas-1.0.0-linux-x86_64.tar.xz
```

**1. Is the key ours?**

```bash
cat zbelthas-release-key-1.pem zbelthas-release-key-2.pem | sha256sum
```

The number must be the fingerprint that we publish, all 64 characters of it, in
**both** places where we publish it:

- our site, `https://zbelthas.com`
- our page on GitHub, `https://github.com/zbelthas`

Do not trust the site alone: who can change the file there can change the number
there too. Somebody you trust who has a Zbelthas can read it to you as well:
Settings, at the bottom.

**2. Did that key sign it?**

```bash
openssl pkeyutl -verify -pubin -inkey zbelthas-release-key-1.pem -rawin -in "$F.sum" -sigfile "$F.sum.ed25519"
```

```bash
openssl pkeyutl -verify -pubin -inkey zbelthas-release-key-2.pem -rawin -in "$F.sum" -sigfile "$F.sum.mldsa87"
```

Each must say `Signature Verified Successfully`. The first needs OpenSSL 3.0 or
later, the second OpenSSL 3.5 or later: `openssl version` tells yours. The second
signature is the one that a quantum computer cannot forge. An OpenSSL between
the two says `Could not read public key`: then only the first signature has been
checked. If yours is 3.5 or later and says that, stop.

**3. Is the file the one that was signed?**

```bash
grep -qxF "$(sha256sum "$F")" "$F.sum" && echo "It is the file that was signed" || echo "STOP: it is not"
```

**4. Is it the latest?**

```bash
cat -v "$F.sum"
```

It says the version and the day it was made. The version must be the latest one,
which we publish beside the fingerprint, in both places: an old one of ours
passes the first three steps too, and may have faults that are known by now.

Only now open it.

## What this does not do

It cannot help on a computer where a malware is already at work: that one can
show you whatever it wants. And it says that the file is what we published, not
that what we published has no faults.

---
*© 2026 Zbelthas Project. Zbelthas™ is a registered trademark.*
