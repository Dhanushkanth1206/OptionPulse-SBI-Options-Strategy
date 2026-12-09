# Deployment overview

## Hosting

The project was deployed to an AWS Lightsail Linux virtual server. Lightsail provides a cloud virtual machine with CPU, memory, storage and network connectivity.

## Remote access

SSH is used for remote terminal administration. SFTP (SSH File Transfer Protocol) is used for secure file transfers. WinSCP provides a Windows graphical interface for connecting to the remote server and downloading output files.

## Typical file-transfer workflow

1. Open WinSCP on Windows.
2. Select SFTP as the file protocol.
3. Enter the Lightsail instance public IP/hostname and SSH port (commonly 22).
4. Authenticate using the configured Linux username and SSH private key.
5. Browse to the directory where the application writes its CSV output.
6. Choose a destination folder in the local (left) panel.
7. Download the required file from the remote (right) panel.

Never place a private key, password, server address or broker credential in this public documentation.

## Operational note

A running Lightsail instance and a running Python process are different things. Restarting the virtual machine is not the same as restarting the application. A production improvement would be to run the application under a Linux service manager such as systemd, add daily session scheduling inside the application, and monitor service logs.

The supplied Python program waits for exact configured clock times and then completes one session before keeping the process alive in a sleep loop. It does not itself implement a complete next-trading-day reset loop.
