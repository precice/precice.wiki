# Git Behind a Restrictive Firewall

--------------------------------------------------------------------------------

## Abstract

--------------------------------------------------------------------------------

From a security perspective, it is common for organizations to protect their
servers by (very) restrictive firewalls.  As a result, for those who have to do
software development and/or administrative duties on such servers, usage of
certain Git features (clone, pull, fetch, etc.), which might involve interaction
with (remote) *Git server* hosts, can be troublesome.  Nevertheless, SSH allows
one to bypass such strict firewalls with a technique known as *remote port
forwarding* or *reverse tunneling*.  This document presents a step-by-step guide
to achieve this.

## Remote Port Forwarding/Reverse Tunneling

--------------------------------------------------------------------------------

See [Wikipedia](http://en.wikipedia.org/wiki/Port_forwarding#Remote_port_forwarding).

### Example

--------------------------------------------------------------------------------

1.  Connect and log into server host (from client host) using the `-R` option
    (see [ssh](http://www.openbsd.org/cgi-bin/man.cgi?query=ssh&sec=1)):

    ```shell
    ssh -R <server-port-number>:<git-server-host-name>:<git-server-port-number> <server-user-name>@<server-host-name>
    ```

    > **NOTE**
    >
    > If [the SSH protocol](http://git-scm.com/book/en/Git-on-the-Server-The-Protocols#The-SSH-Protocol)
    > is available (on Git server host), then typically `22` can be used as
    > `<git-server-port-number>` since
    > > The [standard TCP port](http://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers#Well-known_ports) 22 has been assigned for contacting SSH servers.
    > > ([Wikipedia](http://en.wikipedia.org/wiki/Secure_Shell#Usage))

    As a result, the port specified with `<server-port-number>` (on server host)
    is forwarded to the port specified with `<git-server-port-number>` (on Git
    server host).  This works by allocating a TCP socket (on server host) to
    listen to the port specified with `<server-port-number>`.  Thus, whenever a
    connection is made to the port specified with `<server-port-number>`, the
    connection is forwarded over the SSH *tunnel* (secure channel), and a
    connection is made to the port specified with `<git-server-port-number>`.

    > **NOTE**
    >
    > The port specified with `<server-port-number>` is chosen arbitrarily (should be free port).

2.  Forward Git traffic to the port specified with
    `<server-port-number>`:
    -   Clone the repository specified with `<repository-path>` to server host (from Git server host) using the SSH protocol:

        ```shell
        git clone ssh://git@localhost:<server-port-number>/<repository-path>
        ```

#### Application: SuperMUC and preCICE at GitLab

| Name                       | Value                                   |
|:--------------------------:|:---------------------------------------:|
| `<git-server-host-name>`   | `vmbungartz6.informatik.tu-muenchen.de` |
| `<git-server-port-number>` | `22`                                    |
| `<repository-path>`        | `gatzhamm/precice.git`                  |
| `<server-user-name>`       | `di73fix`                               |
| `<server-host-name>`       | `supermuc.lrz.de`                       |
| `<server-port-number>`     | Any free port (e.g. `12345`)            |