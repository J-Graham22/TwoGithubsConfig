1. Create a second SSH key for the second account
- ssh-keygen -t ed25519 -C "your-second-email@example.com"
2. Add it to Github
3. Add SSH config entry
- ~/.ssh/config
- Add something akin to the following
"""
# Primary account
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519

# Second account
Host github-second
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_second
"""
4. Use the alias when cloning
- Ex: git clone git@github-second:username/repo.git
5. Now create the folder based config
- 1. Edit .gitconfig in the home dir
- 2. Add the following
- - [includeIf "gitdir:~/path/to/dir"]
    path = ~/.gitconfig-second
6. Create second gitconfig (.gitconfig-second)
- [user]
    name = Your Second Name
    email = your-second-email@example.com

# NOTE: This will only work if the repo is cloned with the alias and the changed config will only be present in a cloned repo

# Possible improvements:
- Create an alias to clone with the second account for better shorthand
- Create a script to automate this flow
