termux-setup-storage
pkg install -y termux-api termux-services sudo nano git

termux-clipboard-set "hello"
cat file.txt | termux-clipboard-set
termux-clipboard-get

pkg install -y openssh
sshd
ssh-keygen -t ed25519 -N ''
cat ~/.ssh/id_ed25519.pub
sshd
ifconfig | grep inet

# Install deps

https://github.com/termux/termux-app
https://github.com/termux/termux-boot

# exit su !

pkg update && pkg upgrade -y
pkg install -y cronie 

sv-enable crond
sv up crond

crond