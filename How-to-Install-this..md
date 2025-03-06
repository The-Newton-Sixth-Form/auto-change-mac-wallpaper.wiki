1. Download the code from GitHub
2. Unzip the file. 
3. CMD + Shift + . to show hidden files.
4. Copy ‎.startup_cleanup.sh into ~/
5. Run chmod +x ~/.startup_cleanup.sh in terminal
6. Copy ‎com.user.startupcleanup.plist to ~/Library/LaunchAgents/com.user.startupcleanup.plist
7. Edit the <string>/Users/**newtontech**/.startup_cleanup.sh</string> to the correct username. 
8. launchctl load ~/Library/LaunchAgents/com.user.startupcleanup.plist