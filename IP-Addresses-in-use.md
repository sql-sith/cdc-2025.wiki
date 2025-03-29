# IPs in use in Iseage2

> Note: Isaac P. suggests that you use the format `<hacker-name>-<serverOS>:<Reason for existance>` for your server name.  
> NOTE: The server name (on Iseage2) is entirely seperate from your hostname (on your server), but you should make sure they are related.  
> WARNING: DO NOT use an IP that is already in use under [The List](#the-list).

For the VMs running from [iseage2.iesage.org](iseage2.iesage.org), there need to reserve and use unique IPs.

***PLEASE*** update these lists as applicable, and maybe keep them looking pretty while you're at it.

## Formatting

Under [The List](#the-list):
- `144.76.90.__` is implied for all single number IPS `__`.
- An empty IP field means that the server is using DHCP.
- A `!` shows that this isn't the real hostname, while using the monospace backticks means it's the real hostname.
- A `?` in a field shows that this information is unknown.
- An `@` at the start of the server name indicates a machine/IP we don't control.
- Under Owner, it is preferred that this be a first name, lone surname, or "Hacker Name".

Under [Preservations](#preservations):
- Under Owner, it is preferred that this be a first name, lone surname, or "Hacker Name".
- Under Purpose, choose a simple and clear description.

## The List

| Server Name                   | hostname            | IP                    | Owner    | Type (OS or usage of the IP)|
| ----------------------------- | ------------------- | --------------------- | -------- | --------------------------- |
| AR_Hdst-UbuntuS00:SSHServer   | `sshserver`         | `30`                  | Aksel    | Ubuntu Server               |
| AR_Hdst-UbuntuS01:SSHClient   | `thisonebetterwork` | `29`                  | Aksel    | Ubuntu Server               |
| dc1                           | `dc1`               | `50`                  | Tristan  | Windows Server 2022         |
| dc2                           | `dc2`               | `51`                  | Tristan  | Windows Server 2022         |
| dm1                           | `dm1`               | `52`                  | Tristan  | Ubuntu Server               |
| dm2                           | `dm1`               | `53`                  | Tristan  | Ubuntu Server               |
| client                        | `client`            | `dhcp`                | Tristan  | Ubuntu Client               |
| ?                             | splash              | `55`                  | Henry    | Ubuntu VM                   |
| ?                             | `iuab-cookie`       | `69`                  | Isaac    | Ubuntu VM                   |
| toothless-gator-windows-dc-01 | `tgwin-dc-01`       | `70`                  | Chris    | Windows Server 2022         |
| toothless-gator-windows-dc-01 | `!tgwin-domain      | `71-80`               | Chris    | DHCP pool for tgwin         |
| MichaelUbuntuLike8Now         | `michaelubuntu8`    | `113`                 | Michael  | Ubuntu VM                   |
| ?                             | !Tristian's DHCP    | `200` through `253`   | Tristan  | DHCP Reserved               |
| ?                             | `bob-the-computer`  | ?                     | Dan      | Ubuntu VM                   |
| @Router                       | ?                   | `254`                 | Iseage2  | The Router/Default Gateway  |
| @Proxy Out                    | ?                   | `199.100.16.100:3128` | Iseage2  | Access to the WorldWide Web |

## Preservations

Some users of these IPs would prefer to reserve various IPs for themselves. For example, Tristian R. likes to use multiples of 13.

Even though some servers may already use these preserved IPs, it is respectful (and responsible!) if you consider others, and do not use the IPs listed below unless you have permission from the preserver.

Like above, please keep this list up to date.

| Name      | IPs                 | Purpose              |
| --------- | ------------------- | -------------------- |
| Name      | Multiples of 13/10  | Enter purpose here   |
