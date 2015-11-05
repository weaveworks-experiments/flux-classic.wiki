## Design for getting IP addresses and ports from instances

Tell the system that you want a service that uses the host address, and whichever port on the host is mapped through to `8080`:

    amberctl service add --by-image microwiki/pages --port-mapped 8080

Tell the system that you want a service that uses whatever IP address it gets from inspect (optionally with the specific network), and a set port:

    amberctl service add --by-image microwiki/pages --port 80 [--network overlay]
