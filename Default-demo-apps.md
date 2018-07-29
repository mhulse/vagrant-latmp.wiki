On the “host” computer (i.e. **NOT** the VM), add these lines to your hosts file:

```text
<ip> http.local
<ip> tomcat.local
<ip> node.local
```

On macOS, the hosts file is located at `/private/etc/hosts`; after editing this file, run `dscacheutil -flushcache` from the command line.

- **Tip:** Use [`Hosts.prefpane`](https://github.com/specialunderwear/Hosts.prefpane/downloads) and use a GUI to manage your hosts file.

In your browser, visit <http://http.local>, <http://tomcat.local> and <http://node.local> to view the demo Apache HTTP, Apache Tomcat and Node.js pages, respectively.