    # will need Apache-2.5
    #ProxyWebsocketAsync            ON
    #ProxyWebsocketAsyncDelay       5
    #ProxyWebsocketIdleTimeout       60

    RewriteEngine	on
    SSLProxyEngine      on


    #<<< OpenMeeting
    #

    RewriteRule         ^/raum$ /raum/  [R]
    RewriteRule         ^/saal$ /saal/  [R]


    # 20200326/gj       < https://www.serverlab.ca/tutorials/linux/web-servers-linux/how-to-reverse-proxy-websockets-with-apache-2-4/
    RewriteCond         %{HTTP:Upgrade}         websocket       [NC]
    RewriteCond         %{HTTP:Connection}      upgrade         [NC]
    RewriteRule         (.*)      wss://xmpp.dnb.de/$1  [P,L]

    ProxyPass           /raum   https://xmpp.dnb.de
    ProxyPassReverse    /raum   https://xmpp.dnb.de

    # 20200405/gj       an hack to pass the url fragment to the browser AND to keep the base URL (by using a pseudo query string) despite of proxying
    RewriteCond         %{QUERY_STRING} !as_listener
    RewriteRule         /saal/(.*)$     /saal/$1?as_listener#config.webinar=true        [QSA,NE,R,L,S=1]
    RewriteRule         /saal/(.*)$     https://xmpp.dnb.de/$1                          [P,L]

    #
    #>>>

    #<<< Jitsi-Meet App
    #
    RewriteRule ^(/config.js)$  https://xmpp.dnb.de$1
    #
    #>>>
