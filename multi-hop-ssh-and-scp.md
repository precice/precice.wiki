# Multi-Hop SSH and SCP

--------------------------------------------------------------------------------

## Abstract

--------------------------------------------------------------------------------

Directly accessing a remote host using SSH and/or SCP is usually trivial.
Things change however, when the (remote) *server* host is not directly
accessible from the (local) *client* host, but must be accessed through an
intermediate (remote) *gateway* host.  Nevertheless, SSH and/or SCP can "hop"
(jump) over such a gateway host to reach the server host.  This document
discusses various methods to achieve this.

## Method 1: Local Port Forwarding

--------------------------------------------------------------------------------

See [Wikipedia](http://en.wikipedia.org/wiki/Port_forwarding#Local_port_forwarding).

### The Two-Hop Example

--------------------------------------------------------------------------------

1.  Connect and log into gateway host (from client host) using the `-L` option
    (see [ssh](http://www.openbsd.org/cgi-bin/man.cgi?query=ssh&sec=1)):

    ```shell
    ssh -N -L <client-port-number>:<server-host-name>:<server-port-number> <gateway-user-name>@<gateway-host-name>
    ```

    > **NOTE**
    >
    > Typically `22` should be used as `<server-port-number>` since
    > > The [standard TCP port](http://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers#Well-known_ports) 22 has been assigned for contacting SSH servers.
    > > ([Wikipedia](http://en.wikipedia.org/wiki/Secure_Shell#Usage))

    As a result, the port specified with `<client-port-number>` (on client host)
    is forwarded to the port specified with `<server-port-number>` (on server
    host).  This works by allocating a TCP socket (on client host) to listen to
    the port specified with `<client-port-number>`.  Thus, whenever a connection
    is made to the port specified with `<client-port-number>`, the connection is
    forwarded over the SSH *tunnel* (secure channel), and a connection is made to
    the port specified with `<server-port-number>`.

    > **NOTE**
    >
    > The port specified with `<client-port-number>` is chosen arbitrarily (should be free port).

2.  Forward SSH and/or SCP traffic to the port specified with
    `<client-port-number>` (so that traffic goes over the established SSH tunnel
    directly to server host):
    -   Connect and log into server host (from client host) using the `-p` option
        (see [ssh](http://www.openbsd.org/cgi-bin/man.cgi?query=ssh&sec=1)):

        ```shell
        ssh -p <client-port-number> <server-user-name>@<client-host-name>
        ```
    -   Copy file(s) to server host (from client host) using the `-P` option (see
        [scp](http://www.openbsd.org/cgi-bin/man.cgi?query=scp&sec=1)):

        ```shell
        scp -P <client-port-number> <file> ... <server-user-name>@<client-host-name>:<directory>
        ```

    > **NOTE**
    >
    > Typically `localhost` can be used as `<client-host-name>`.

#### Application: SuperMUC

| Name                   | Value                                |
|:----------------------:|:------------------------------------:|
| `<client-host-name>`   | `localhost`                          |
| `<client-port-number>` | Any free port (e.g. `54321`)         |
| `<gateway-user-name>`  | Your SCCS account/login/user         |
| `<gateway-host-name>`  | `atsccs30.informatik.tu-muenchen.de` |
| `<server-user-name>`   | `di73fix`                            |
| `<server-host-name>`   | `supermuc.lrz.de`                    |
| `<server-port-number>` | `22`                                 |

