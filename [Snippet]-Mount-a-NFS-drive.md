### References:

 * [Setting up an NFS Client](http://www.tldp.org/HOWTO/NFS-HOWTO/client.html)
 * [Mounting WD My Cloud to Ubuntu 13.10 folder](http://www.blogs.digitalworlds.net/softwarenotes/?p=284)
 * [Setting up an NFS Server and Client on Debian Wheezy](https://www.howtoforge.com/install_nfs_server_and_client_on_debian_wheezy)

### Required:

 * Snippet: [Setup-sudoedit](https://github.com/Ericmas001/debian-helper/wiki/%5BSnippet%5D-Setup-sudoedit)

***

`sudoedit /etc/fstab`

```
192.168.1.21:/media/wdmycloud/shares     /shared      nfs       rw,soft,intr,rsize=8192,wsize=8192,addr=192.168.1.21      0     0
```