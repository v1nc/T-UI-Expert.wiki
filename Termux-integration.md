## To get Termux working with T-UI Expert, you need to:
1. Install latest TUI-Expert,
2. Remove Termux if you have another version installed(maybe backup files?)
3. Install a modified version of Termux, that has "exported" enabled: [download](https://github.com/v1nc/termux-app/releases)
4. Allow T-UI Expert to run Termux task(`apps -st T-UI Expert` -> App permissions -> Additional permissions -> Termux Service -> Allow)
5. Allow storage permissions for Termux(`apps -st Termux` -> App permissions -> Storage -> Allow)
6. Try it out: `termux pkg install nmap -y`