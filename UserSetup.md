The recommended user set-up to run TrueConnect-Link
1. Create a Group that has read, write and execute privileges on the installation directory of TrueConnect-Link, call this group "TrueConnectLink".
2. Create a local user or have you domain administrator create a domain user if one is required to access network resources.
3. Add this user to the TrueConnectLink group.
4. Ensure the user has read permissions on the locations of the data files.
5. If you are using OnSuccess actions make sure that the user has the permissions required to execute those actions, such as modify if you want to delete files after upload.