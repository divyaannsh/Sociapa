# Fix: GitHub Repository Not Found Error

## Issue
When cloning a private repository with collaborator access, you get:
```
remote: Repository not found.
fatal: repository 'https://github.com/gagan257/ads-dashboard.git/' not found
```

This happens because GitHub requires authentication for private repositories, even if you have collaborator access.

---

## Solutions (Choose One)

### Solution 1: Use SSH (Recommended)

SSH is the most secure and convenient method for private repositories.

#### Step 1: Check if you have SSH keys

```bash
ls -al ~/.ssh
```

Look for files named `id_rsa.pub` or `id_ed25519.pub`. If they exist, skip to Step 3.

#### Step 2: Generate SSH key (if you don't have one)

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

- Press Enter to accept default file location
- (Optional) Enter a passphrase for extra security

#### Step 3: Add SSH key to GitHub

1. **Copy your public key:**
   ```bash
   # For ed25519 (newer, recommended)
   cat ~/.ssh/id_ed25519.pub
   
   # OR for RSA (older)
   cat ~/.ssh/id_rsa.pub
   ```

2. **Add to GitHub:**
   - Go to: https://github.com/settings/keys
   - Click "New SSH key"
   - Paste your public key
   - Click "Add SSH key"

#### Step 4: Clone using SSH

```bash
# Clone using SSH instead of HTTPS
git clone git@github.com:gagan257/ads-dashboard.git
```

---

### Solution 2: Use Personal Access Token (HTTPS)

If you prefer HTTPS, use a Personal Access Token instead of password.

#### Step 1: Create Personal Access Token

1. Go to: https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Name it (e.g., "Local Development")
4. Select scopes:
   - ✅ `repo` (full control of private repositories)
   - ✅ `read:org` (optional, if in organizations)
5. Click "Generate token"
6. **Copy the token immediately** (you won't see it again!)

#### Step 2: Clone using token

```bash
# Use token as password when prompted
git clone https://github.com/gagan257/ads-dashboard.git

# When prompted:
# Username: your_github_username
# Password: paste_your_personal_access_token
```

#### Step 3: Store credentials (optional)

To avoid entering token every time:

**macOS:**
```bash
# Store in macOS Keychain
git config --global credential.helper osxkeychain
```

**Linux:**
```bash
# Store in cache (15 minutes)
git config --global credential.helper cache

# OR store permanently (less secure)
git config --global credential.helper store
```

---

### Solution 3: Use GitHub CLI (gh)

The easiest method if you have GitHub CLI installed.

#### Step 1: Install GitHub CLI

**macOS:**
```bash
brew install gh
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt install gh

# Or download from: https://cli.github.com/
```

#### Step 2: Authenticate

```bash
gh auth login
```

Follow the prompts to authenticate via browser or token.

#### Step 3: Clone

```bash
gh repo clone gagan257/ads-dashboard
```

---

## Quick Fix Commands

### For SSH (Most Common Solution)

```bash
# 1. Check SSH key
cat ~/.ssh/id_ed25519.pub

# 2. If no output, generate one:
ssh-keygen -t ed25519 -C "your_email@example.com"

# 3. Copy the public key and add to GitHub (see Solution 1, Step 3)

# 4. Test connection
ssh -T git@github.com
# Should see: "Hi username! You've successfully authenticated..."

# 5. Clone using SSH
git clone git@github.com:gagan257/ads-dashboard.git
```

### For Personal Access Token

```bash
# 1. Create token at: https://github.com/settings/tokens

# 2. Clone (will prompt for username and token)
git clone https://github.com/gagan257/ads-dashboard.git

# 3. Username: your_github_username
#    Password: paste_your_personal_access_token
```

---

## Verify Access

After setting up authentication, verify you have access:

```bash
# Test SSH connection
ssh -T git@github.com

# Expected output:
# Hi gagan257! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Common Issues

### Issue 1: "Permission denied (publickey)"

**Solution**: SSH key not added to GitHub or not loaded in ssh-agent.

```bash
# Add key to ssh-agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Verify key is added
ssh-add -l
```

### Issue 2: "Authentication failed" with HTTPS

**Solution**: Personal Access Token expired or incorrect.
- Create a new token at https://github.com/settings/tokens
- Update stored credentials:
  ```bash
  # macOS - remove old credentials
  git credential-osxkeychain erase
  host=github.com
  protocol=https
  
  # Then clone again with new token
  ```

### Issue 3: "Repository not found" even after authentication

**Solutions**:
1. Verify you have collaborator access:
   - Go to: https://github.com/gagan257/ads-dashboard/settings/access
   - Check if your username is listed

2. Verify repository name is correct (case-sensitive)

3. Try accessing repository in browser first:
   - https://github.com/gagan257/ads-dashboard

---

## Recommended Approach

**For long-term development: Use SSH**

✅ More secure
✅ No need to enter credentials repeatedly
✅ Works seamlessly with push/pull operations
✅ Standard practice for developers

**For one-time clone: Use Personal Access Token**

✅ Quick setup
✅ No SSH configuration needed
✅ Good for occasional use

---

## Summary

The repository is likely **private**, so you need to authenticate. Choose one method:

1. **SSH** (Recommended): `git clone git@github.com:gagan257/ads-dashboard.git`
2. **Personal Access Token**: Create token and use with HTTPS clone
3. **GitHub CLI**: `gh repo clone gagan257/ads-dashboard`

After authentication, the clone should work! 🚀

