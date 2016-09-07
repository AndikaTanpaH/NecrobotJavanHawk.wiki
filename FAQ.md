##### Q: Why JavanHawk cannot connect?
> A: Make sure to enable UseWebsocket on necrobot config.json
>
> ```
> "UseWebsocket": true,
> "WebSocketPort": 14251,
> ```
> In the JavanHawk, the url on the config page should match the port you configured on bot side (both have the same default).

##### Q: Why snipe function to slow?
> A: Its happend from the web snipe source, check setting and change default timeout. Default timeout is 20 seconds (available at JavanHawk version 1.0.1), if changed server will eliminated time for grab snipe data. IMHO too much request on there.

##### Q: Why snipe didnt show anything on necrobot?
> A: Make sure check necrobot config.json, on HumanWalkingSnipe and change it to false

##### Q: Why snipe show always cannot find pokemon on necrobot?
> A: IMHO its fake coordinate :crying_cat_face: or something happend with the config.json