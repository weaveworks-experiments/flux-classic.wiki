## Design for getting IP addresses and ports from instances

Tell the system that you want a service that uses the host address, and whichever port on the host is mapped through to `8080`:

    amberctl service add --by-image microwiki/pages --mapped-port 8080

Tell the system that you want a service that uses whatever IP address it gets from inspect (optionally with the specific network), and a set port:

    amberctl service add --by-image microwiki/pages --fixed-port 80 [--net overlay]

These arguments tend to interact though; e.g., if you choose `--net` and `--mapped-port` you're saying to use the IP given for the network mentioned, but also to use the IP mapped for the port given. Similarly, you could supply `--net` without a port, and what is that supposed that do?
