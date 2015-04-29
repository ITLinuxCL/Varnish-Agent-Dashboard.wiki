As suggested in the ToDo, it would be useful to use the commands available in the Varnish Agent

Until this happens you can run both side by side by sym-linking from the original Varnish Agent page to the Varnish Agent Dashboard. 

Example

    cd /usr/share/varnish-agent/html
    ln -s /var/www/html/Varnish-Agent-Dashboard/ status

start/stop Varnish agent with the init.d script

    /etc/init.d/varnish-agent restart

then visit 

http://VARNISH_IP:6085/html/ 

for the original agent and

http://VARNISH_IP:6085/html/status/index.html 

for the new Dashboard.