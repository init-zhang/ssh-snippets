# SSH Snippets

## Key Generation

```
ssh-keygen
```

- GitHub docs say add `-C "GitHub email"`
- You can change the key type using `t dsa | ecdsa | ecdsa-sk | ed25519 | ed25519-sk | rsa`
- For GitHub ed25519 or rsa with `-b 4096`
- See `man ssh-keygen` and <https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent>

## GitHub SSH Config

The default filename, e.g. ed25519, is inconvenient and should be changed to something else. Add the following in `~/.ssh/config`:

```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-private-key
```

Format for remote SSH: `git@github.com:user/repo.git`

E.g. `git@github.com:init-zhang/ssh-snippets.git`
