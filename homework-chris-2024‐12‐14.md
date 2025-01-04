# Bronze Level: Keypairs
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

## Step 3: Copy the Public Key from the Client to the Server

To do this manually, you need to copy the contents of your `.pub` file, transport it to the server, and append it to the `~/.ssh/authorized_keys` file for the target user. This is tedious and can be error-prone. Fortunately, the SSH suite of programs provides the `ssh-copy-id` utility to do this for you. The syntax is `ssh-copy-id -i <location of public key file> username@ssh-server`. The `-i` parameter in SSH commands stands for "identity file."

```bash
taipei-chris@taipei:~$ ssh-copy-id -i ~/.ssh/demo-keypair.pub canton-chris@canton.area51.network
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/taipei-chris/.ssh/demo-keypair.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
canton-chris@canton.area51.network's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'canton-chris@canton.area51.network'"
and check to make sure that only the key(s) you wanted were added.
```

## Step 4: Connect!

Now we are ready to use our keypair to connect to the SSH server (`canton`, in my case) from the SSH client (`taipei`).
### Explicitly Specifying the Keypair (Identity File)

Since I have deliberately used a nonstandard keyname, the suggested ssh command won't be able to find it automatically. Instead, we need to provide the location of our _private_ key file corresponding to the public key we put on the SSH server.

```bash
taipei-chris@taipei:~$ # try to connect without specifying identity file:
taipei-chris@taipei:~$ ssh canton-chris@canton.area51.network
canton-chris@canton.area51.network's password: ^C
taipei-chris@taipei:~$ # the password prompt means our keypair was not used to log us in ^

taipei-chris@taipei:~$ # connect by specifying identity file:
taipei-chris@taipei:~$ ssh canton-chris@canton.area51.network -i ~/.ssh/demo-keypair
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-51-generic x86_64)
<lots of messages removed>
Last login: Fri Jan  3 20:10:13 2025 from 192.168.3.18
canton-chris@canton:~$
```

### Automatically Specifying the Keypair (Identity File)

You can easily configure which private key should be used to authenticate to each SSH server. This configuration is stored in the file `~/.ssh/config`. To show how this works, suppose that the file `~/.ssh/config` for `taipei-chris` has the following content:

```text
Host canton.area51.network
  IdentityFile ~/.ssh/demo-keypair
```

This tells the SSH subsystem that if a request is made to connect to `canton.area51.network`, then the first private key to attempt to connect with is `~/.ssh/demo-keypair`. After this is in place, you can log in very simply:

```bash
taipei-chris@taipei:~$ ssh canton-chris@canton.area51.network
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-51-generic x86_64)
<lots of messages removed>
Last login: Fri Jan  3 20:13:53 2025 from 192.168.3.18
canton-chris@canton:~$
```

You can put multiple hostnames, separated by spaces, on a single config entry so that you don't have to create separate entries if you use the same key for multiple hosts or have more than one name for the same host.

```text
Host canton.area51.network canton
  IdentityFile ~/.ssh/demo-keypair
```

You can even use arbitrary hostnames and redirect them to real hostnames with different identity files. This is useful for situations where you have multiple ways that you connect to the same host. For example, I have two accounts on GitHub:

```text
Host github-cleonard-godaddy
  Host github.com
  IdentityFile ~/.ssh/github-cleonard-godaddy
  User cleonard-godaddy

Host github-sql-sith
  Host github.com
  IdentityFile ~/.ssh/github-sql-sith
  User sql-sith
```  

With this `config` file, if I use the SSH protocol with GitHub, then if I tell my GitHub client that the server name is `github-cleonard-godaddy` (instead of `github.com`), the SSH layer will find that `Host` entry in the `config` file, redirect the connection to `github.com`, and automatically use the `github-cleonard-godaddy` key to connect me to the `cleonard-godaddy` user. Similarly, if I tell my GitHub client that my repo is stored on a server named `github-sql-sith`, the SSH layer will redirect the connection to `github.com` and use the `github-sql-sith` key file to automatically connect me to the `sql-sith` user. The same behavior will occur for any program that uses SSH protocols, including `ssh` itself.