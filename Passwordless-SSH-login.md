## Add ssh key for login
STEP 1: `cd ~ ` <br>
STEP 2: `cd .ssh` <br>
STEP 3: `ssh-keygen -t rsa` <br>
STEP 4: When prompted to enter file to which to save the key: don't type anything and press ENTER <br>
STEP 5: You'll be prompted for a passphrase: press ENTER to continue without a passphrase, else type one and press ENTER <br>
STEP 6: `ssh-copy-id -i ~/.ssh/id_rsa.pub garimaqs@whatever.i.needto.login.to.com` <br>
STEP 7: ` ssh garimaqs@whatever.i.needto.login.to.com` <br>
You'll be asked to enter the password at the first login, but there on you'll be able to login passwordless. 


***
## Change passphrase of existing ssh key
STEP 1: `cd ~/.ssh` <br>
STEP 2: `ssh-keygen -p` <br>
STEP 3: You'll be prompted to enter the file to which the key is stored, it will be one of the files in the .ssh directory <br>
STEP 4: You'll be prompted to enter the old passphrase <br>
STEP 5: You'll be prompted to enter the new passphrase, and then confirm it. <br>
