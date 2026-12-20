---
title: "Restrict external SSH connections to public key authentication only."
description: "This explains how to configure settings that allow password authentication within the LAN while allowing only public key authentication from external sources. By combining Match Address and AuthenticationMethods in sshd_config, it achieves authentication restrictions based on the source IP address."
pubDatetime: 2026-12-20T19:18:00+09:00
---
In OpenSSH, by combining `Match Address` and `AuthenticationMethods`, you can restrict authentication methods based on the source IP address.

To allow password authentication within the LAN and allow only public key authentication from external sources, add the following to the end of `/etc/ssh/sshd_config`.

```ssh_config
Match Address *,!192.168.0.0/16
    AuthenticationMethods publickey
    PubkeyAuthentication yes
    PasswordAuthentication no
    KbdInteractiveAuthentication no

Match Address 192.168.0.0/16
    AuthenticationMethods any
    PasswordAuthentication yes
```

Check the syntax of the configuration file and reload the SSH service.

```bash
sudo sshd -t
sudo systemctl reload sshd
```

This applies the following authentication methods depending on the connection source.

| Connection source | Authentication method |
|---|---|
| `192.168.0.0/16` | Any enabled authentication method, such as password authentication |
| All others | Public key authentication only |

`AuthenticationMethods publickey` alone can restrict authentication methods, but as a precaution, normal password authentication and keyboard-interactive authentication are also explicitly disabled.

Before changing the configuration, make sure you can connect successfully using public key authentication.

Reference: [sshd_config(5) - OpenBSD manual pages](https://man.openbsd.org/sshd_config)
