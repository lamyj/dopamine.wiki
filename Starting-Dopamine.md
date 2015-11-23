# Starting Dopamine

For
[Debian-based](https://github.com/lamyj/dopamine/blob/release/v0.4.0/dopamine_init_debian.sh) and
[Redhat-based](https://github.com/lamyj/dopamine/blob/release/v0.4.0/dopamine_init_redhat.sh)
distributions, init scripts are provided.

The Debian script will run Dopamine as the `dopamine` user, and the path to the
configuration file must be provided in the `DAEMON_OPTS` variable, just below
the `NAME` declaration.

The Redhat script will run dopamine as root, and the path to the
configuration file must be provided in the `dopamine_options` variable, just
below the `dopamine` declaration.
