# Guide in how to GPG Sign commits

## Step 1

Establish your GPG key and set up gpg on your system

## Step 2

Set up ```.gitconfig``` file with the following details below

```
[user]
	name = YOUR NAME
	email = YOUR EMAIL
	signingkey = YOUR GPG Key
[commit]
	gpgsign = true
```

Your GPG Key can be grabbed from ```gpg --list-keys```

## Step 2b

In addition you might need to add the following to ```.profile``` if commits aren't working

```bash
if ! command -v gpg 2>&1 1>/dev/null; [ "$?" -ne "0" ]; then
    export GPG_TTY=$(tty)
fi
```