To use `git-crypt` with your GitHub Actions workflow, you'll need to follow these steps:

1. Initialize `git-crypt` in your repository:

   ```
   git-crypt init
   ```

2. Create a `.gitattributes` file in your repository root, specifying the Terraform state files you want to encrypt:

   ```
   # .gitattributes
   *.tfstate filter=git-crypt diff=git-crypt
   *.tfstate.backup filter=git-crypt diff=git-crypt
   ```

3. Add the GPG key of the GitHub Actions runner to the list of trusted keys:

   ```
   git-crypt add-gpg-user KEY_ID
   ```

   Replace `KEY_ID` with the ID of the GPG key you want to use.

4. Commit the changes and push to your remote repository:

   ```
   git add .gitattributes
   git commit -m "Configure git-crypt"
   git push
   ```

5. Add the GPG private key and passphrase as secrets in your GitHub repository:

   - `ACTIONS_GPG_PRIVATE_KEY`: The GPG private key that corresponds to the public key you added in step 3.
   - `ACTIONS_GPG_PASSPHRASE`: The passphrase for the GPG private key, if you use a passphrase when creating the key.

6. Update your GitHub Actions workflow to import the GPG key and decrypt the Terraform state files:

   ```yaml
   jobs:
     plan:
       runs-on: ubuntu-latest
       # ...

       steps:
         # ...
         - name: Install git-crypt
           run: |
             sudo apt-get update
             sudo apt-get install -y git-crypt

         - name: Import GPG key
           run: |
             echo "${{ secrets.ACTIONS_GPG_PRIVATE_KEY }}" | gpg --import --batch
           env:
             ACTIONS_GPG_PRIVATE_KEY: ${{ secrets.ACTIONS_GPG_PRIVATE_KEY }}

         - name: Unlock encrypted files with git-crypt
           run: |
             echo "${{ secrets.ACTIONS_GPG_PASSPHRASE }}" | git-crypt unlock -p
           env:
             ACTIONS_GPG_PASSPHRASE: ${{ secrets.ACTIONS_GPG_PASSPHRASE }}

         # ... Rest of the steps
   ```

Now your GitHub Actions workflow should be able to decrypt the Terraform state files during the `plan` job.

See the page on creating a GPG key for how to do that.

If you didn't use a passphrase for your GPG key, you can simply remove the `-p` flag and the passphrase input when running `git-crypt unlock` in your GitHub Actions workflow. Here's the updated code:

```yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    # ...

    steps:
      # ...
      - name: Install git-crypt
        run: |
          sudo apt-get update
          sudo apt-get install -y git-crypt

      - name: Import GPG key
        run: |
          echo "${{ secrets.ACTIONS_GPG_PRIVATE_KEY }}" | gpg --import --batch
        env:
          ACTIONS_GPG_PRIVATE_KEY: ${{ secrets.ACTIONS_GPG_PRIVATE_KEY }}

      - name: Unlock encrypted files with git-crypt
        run: git-crypt unlock
        env:
          ACTIONS_GPG_PASSPHRASE: ${{ secrets.ACTIONS_GPG_PASSPHRASE }}

      # ... Rest of the steps
```

With this change, your GitHub Actions workflow will still be able to use `git-crypt unlock` without the need for a passphrase. However, keep in mind that not using a passphrase for your GPG key reduces the security of the key. Anyone who gets access to the private key can use it without knowing the passphrase.

### Triggering It to Run
When you add a new .gitattributes file or update the existing one with new rules for git-crypt, the new encryption rules will only be applied to the files in subsequent commits. The files in the existing commits and the remote repository will not be automatically encrypted.

To apply the encryption rules to the files in your repository, you need to touch and re-commit the files you want to encrypt.

After that, GitHub will automatically decrypt the file during the run, without ever exposing your secrets. It's magic.