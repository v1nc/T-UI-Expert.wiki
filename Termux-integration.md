## To get Termux working with T-UI Expert, you need to:
1. Install latest TUI-Expert,
2. Remove Termux if you have another version installed(maybe backup files?)
3. Remove all Termux addons
4. Install a modified version of Termux, that has "exported" enabled: [download](https://github.com/v1nc/termux-app/releases)
5. Allow T-UI Expert to run Termux task(`apps -st T-UI Expert` -> App permissions -> Additional permissions -> Termux Service -> Allow)
If there is no additional permissions visible, you can fix it with root: 
`su -c pm grant de.reckendrees.systems.tui.expert com.termux.permission.TERMUX_SERVICE` 
if you dont have root, you need to connect via adb and use 
`adb shell pm grant de.reckendrees.systems.tui.expert com.termux.permission.TERMUX_SERVICE`
6. Allow storage permissions for Termux(`apps -st Termux` -> App permissions -> Storage -> Allow)
7. Try it out: `termux pkg install nmap -y`