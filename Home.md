Welcome to the miwifi-ss wiki!


ipset -N gfwlist iphash -!  
iptables -t nat -A PREROUTING -p tcp -s 192.168.31.110 -j REDIRECT --to-port 1081  
iptables -t nat -A PREROUTING -p tcp -m set --match-set gfwlist dst -j REDIRECT --to-port 1081  