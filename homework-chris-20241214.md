## _this page is a work in progress

###### _Note: Do NOT change the document's title (`homework chris 20241214` in this example). Document titles serve as links in the Wiki._

Here are my answers to the homework assigned on ~2024-12-14~ 2024-12-21 and due on ~2024-12-21~ 2024-12-28. I started with two clean instances of Ubuntu, one named `canton` (my OpenSSH Server) and the other named `taipei` (the OpenSSH Client).

## Step One: Install OpenSSH on the Server

```bash
# on the server:
sudo apt update
sudo apt install openssh-server openssh-client
```

Reboot the server if `apt` tells you to.

##### _Note: OpenSSH Server will install the OpenSSH Client as a dependency. You can verify this by running `apt show openssh-server` and looking at the `Depends` section. Technically, this means you don't have to include `openssh-client` in the `apt install` command.

## Step Two: Generate a Keypair on the Client

In the following command, we specify the following parameters:

* `-t ed25519` specifies using elliptic curve encryption
  * This is a more secure algorithm that RSA, which is `ssh-keygen`'s default.
  * Just to give returning students flashback trauma, the `d` in `ed25519` stands for `Diffie-Hellman`.
* `-f /home/<username>/.ssh/demo-keypair` tells `ssh-keygen` where to store the output files.
  * Replace `<username>` with your username so that you use your home folder.
  * The private key will have the exact name you specify.
  * The public key will be stored in `/home/<username>/.ssh/demo-keypair.pub.`
  * You must put your keypairs into your `.ssh` folder, which `ssh-keygen` will create for you if necessary.
  * I am intentionally using a non-default keypair name, so that some things we do later will be easier to understand.
* `-C "your_user_name"` isn't needed, but it puts a comment on the certificate. A lot of people use their email address.
* `-N ''` tells `ssh-keygen` that you don't want a passphrase for the private key.
  * If you do want your private key to have a passphrase, you have two options:
    * Type it into the `-N` argument.
      * This puts the passphrase into the command line and makes it discoverable by tools like `ls`.
    * Remove the `-N` argument, and `ssh-keygen` will prompt you for a password.
      * This keeps the passphrase out of the command line but makes key creation less-easily scriptable.

```bash
# on the client:
taipei-chris@taipei:~$ ssh-keygen -t ed25519 -f /home/taipei-chris/.ssh/demo-keypair -C taipei-chris -N ''
Generating public/private ed25519 key pair.
Created directory '/home/taipei-chris/.ssh'.
Your identification has been saved in /home/taipei-chris/.ssh/demo-keypair
Your public key has been saved in /home/taipei-chris/.ssh/demo-keypair.pub
The key fingerprint is:
SHA256:zA0KPIo7MU000000000000000000000000HzvV2VlxY taipei-chris
The key's randomart image is:
+--[ED25519 256]--+
|  .o.  ..        |
|  .o+ .. .       |
|   =+o  o.. .  E |
|0000000000000000+|
|0000000000000000+|
|0000000000000000B|
|+        . .. o*.|
| .          o...+|
|           . .. o|
+----[SHA256]-----+
```