* `nmap` shows port 53 closed
* port 53 fermer
* install UFW
* add rule for port 22 and 53
* enable firewall
* change named.conf to :
// If you have problems and are behind a firewall:
	query-source address * port 53;
* changed docker run command to map port 53 (`docker run -d -p 53:53 xxxxx`)