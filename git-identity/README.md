# git-identity

A CLI utility for managing git identities and SSH keys for GitHub repositories.

## Introduction

When working with multiple GitHub accounts (e.g., personal and work accounts), you need to:

1. Configure different git user names and emails for different repositories
2. Use different SSH keys for authentication, since GitHub doesn't allow the same SSH key to be used across multiple accounts

This utility solves both problems by:

- Setting the local git identity (user.name and user.email) based on an email address
- Managing SSH keys with a hostname alias scheme that automatically selects the correct key based on the configured identity

The username is automatically derived from the email address (e.g., `john.doe@example.com` becomes "John Doe"), so you only need to provide the email.

## Installation

Copy the `git-identity` script to a directory in your PATH:

```bash
cp git-identity ~/.local/bin/
# or
sudo cp git-identity /usr/local/bin/
```

## Usage

### Setting Git Identity

Set the git identity for the current repository:

```bash
git-identity john.doe@example.com
```

This sets `user.name` to "John Doe" and `user.email` to "john.doe@example.com" for the local repository.

### Viewing Current Identity

```bash
git-identity show
```

Shows the current local git identity and associated SSH configuration.

### Clearing Identity

```bash
git-identity clear
```

Removes the local git identity configuration.

### Creating SSH Keys

Create an SSH key for a new identity:

```bash
git-identity create john.doe@example.com
```

This:
- Generates an ED25519 SSH key at `~/.ssh/gitid_john_doe`
- Adds an entry to `~/.ssh/config` mapping `john.doe.github.com` to `github.com` with the correct key
- Displays the public key for adding to GitHub

### Listing SSH Keys

```bash
git-identity list
```

Lists all SSH keys managed by git-identity (those with the `gitid_` prefix).

### Showing Public Key

```bash
git-identity pubkey john.doe@example.com
```

Outputs the public key for the specified identity (useful for copying to GitHub).

### Deleting SSH Keys

```bash
git-identity delete john.doe@example.com
```

Removes the SSH key and its SSH config entry (with confirmation).

## SSH Host Alias Scheme

Each identity gets a unique hostname alias for GitHub:

| Email | Host Alias |
|-------|------------|
| john.doe@example.com | john.doe.github.com |
| jane_smith@company.org | jane-smith.github.com |

Use this alias in your git remote URLs:

```bash
# Clone using the host alias
git clone git@john.doe.github.com:username/repo.git

# Update existing remote
git remote set-url origin git@john.doe.github.com:username/repo.git
```

The SSH config automatically routes these aliases to `github.com` with the correct SSH key.

## Example Workflow

1. Create SSH keys for your identities:
   ```bash
   git-identity create personal@gmail.com
   git-identity create work@company.com
   ```

2. Add the public keys to your respective GitHub accounts

3. Clone repositories using the appropriate host alias:
   ```bash
   git clone git@personal.github.com:myuser/personal-project.git
   git clone git@work.github.com:company/work-project.git
   ```

4. The git identity is set when you clone. For existing repositories:
   ```bash
   cd personal-project
   git-identity personal@gmail.com
   git remote set-url origin git@personal.github.com:myuser/personal-project.git
   ```

## How This Script Was Created

This utility was created through an interactive session with Claude Code, Anthropic's CLI tool for software development assistance. The script was developed iteratively based on requirements provided during the conversation.

The AI model used was **Claude Opus 4.5** (claude-opus-4-5-20251101).

### Prompts Used

The following prompts were provided to create this utility:

**Prompt 1** - Initial script creation:

> I would like to create a CLI utility that helps with management of git identities. A git identity can be configured for the local cloned repository using the "git config" commands. Specifically the user name and user email need to be set. I'd like a bash script that automates this process. It can have the restriction that the user name constructed from the email address, therefore only the email address needs to be supplied as an argument.

**Prompt 2** - Adding SSH key management:

> Thank you the script looks good. Please add additional functionality to the script that allows the creation and management of ssh keys for git identities. There should be a command to create a new identity/ssh key and a command to list the available ssh keys. The ssh keys need to be created such that they are usable for github. Store the key files (private and public) in the regular .ssh subdirectory under the user's home directory. Prefix the file names with some short reasonably unusual string to differentiate them from other ssh keys that the user may also store in the directory. A host name scheme will be used to support automated selection of the correct ssh key for the currently configured git identity (configured using the existing script). This scheme will use a special host name alias in place of the usual "github.com". For example "example-user.github.com" in place of "github.com" for the identity example_user@example.com. To support this scheme an entry will be added to the user's ssh config file (the file ~/.ssh/config) that maps the alias to the real host name (github.com) and selects the correct ssh key. I hope that scheme made sense. The basic idea is to allow a different ssh key to be selected depending on the git identity configured. Because github does not permit the same ssh key to be uploaded for more than one github user, it is necessary to have some sort of scheme like this with different keys.

**Prompt 3** - Documentation:

> Thank you the script works well. Please write some basic documentation for this utility/script into the file README.md in the current directory. I've already created the file but it is empty. Please include a short introduction that describes the purpose for the utility and then some usage information and lastly include a section on how the script was created, including that the LLM used was Opus 4.5.
