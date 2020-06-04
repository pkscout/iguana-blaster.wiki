Configuring iguana-blaster in client mode is 99% the same as configuring it in standalone mode.  There are three additional options for client mode below.  In addition, `path_to_IGC` is ignored for client mode.  Other than that, please see the standalone configuration page for information on configuring iguana-blaster.

`blaster_type = 'iguanair-server'` (for versions before 3.x it is `'iguanair-websocket'`)<br />
This is required to activate client/server mode.

`ws_ip = 'xxx.xxx.xxx.xxx'`<br />
You must supply the IP address of the iguana-blaster server.

`ws_port = xxxx`<br />
By default iguana-blaster sends commands to the server on port 9001.  If you need to use a different port, add it here.