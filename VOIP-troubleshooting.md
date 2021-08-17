## Unable to login
### error message
```bash
[Aug 17 08:19:48] NOTICE[68]: chan_sip.c:28938 handle_request_register: Registration from '<sip:300@sip.l2-6.ephec-ti.be;transport=UDP>' failed for '95.182.241.135:35930' - Wrong password
```
### how to resolve
1. look at logs
- messages.log
```
[Aug 17 08:34:55] Asterisk 16.2.1~dfsg-1+deb10u2 built by nobody @ buildd.debian.org on a unknown running Linux on 2020-08-26 22:53:40 UTC
[Aug 17 08:34:55] NOTICE[1] loader.c: 329 modules will be loaded.
[Aug 17 08:34:56] NOTICE[1] res_config_ldap.c: No directory user found, anonymous binding as default.
[Aug 17 08:34:56] ERROR[1] res_config_ldap.c: No directory URL or host found.
[Aug 17 08:34:56] ERROR[1] res_config_ldap.c: Cannot load LDAP RealTime driver.
[Aug 17 08:34:56] NOTICE[1] cdr.c: CDR simple logging enabled.
[Aug 17 08:34:56] NOTICE[1] res_smdi.c: No SMDI interfaces are available to listen on, not starting SMDI listener.
[Aug 17 08:34:56] WARNING[1] res_phoneprov.c: Unable to find a valid server address or name.
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#source' at line 1 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 2 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 3 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 4 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#bindport' at line 8 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#more' at line 11 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#srvlookup' at line 14 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#Disabling' at line 15 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#disallow' at line 18 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 21 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allowoverlap' at line 24 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#hasvoicemail' at line 27 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#callwaiting=' at line 30 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#language' at line 35 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#trustrpid' at line 38 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#sendrpid' at line 41 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#-------------------------------------------------------' at line 47 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 48 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#externip' at line 49 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#qualify' at line 56 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#nat' at line 58 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#localnet' at line 60 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#localnet=192.168.x.0/255.255.255.0' at line 61 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#--------------------------------------------------------' at line 63 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#user' at line 64 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#source' at line 1 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 2 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 3 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 4 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#bindport' at line 8 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#more' at line 11 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#srvlookup' at line 14 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#Disabling' at line 15 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#disallow' at line 18 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 21 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allowoverlap' at line 24 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#hasvoicemail' at line 27 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#callwaiting=' at line 30 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#language' at line 35 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#trustrpid' at line 38 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#sendrpid' at line 41 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#-------------------------------------------------------' at line 47 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 48 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#externip' at line 49 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#qualify' at line 56 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#nat' at line 58 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#localnet' at line 60 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#localnet=192.168.x.0/255.255.255.0' at line 61 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#--------------------------------------------------------' at line 63 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#user' at line 64 of /etc/asterisk/sip.conf
[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '1' lacks type
[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '100' lacks type
[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '200' lacks type
[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '300' lacks type
[Aug 17 08:34:56] NOTICE[1] chan_mgcp.c: Unable to load config mgcp.conf, MGCP disabled
[Aug 17 08:34:56] NOTICE[1] chan_skinny.c: Configuring skinny from skinny.conf
[Aug 17 08:34:56] NOTICE[1] chan_skinny.c: Unable to load config skinny.conf, Skinny disabled.
[Aug 17 08:34:56] ERROR[1] ari/config.c: No configured users for ARI
[Aug 17 08:34:56] NOTICE[1] confbridge/conf_config_parser.c: Adding default_menu menu to app_confbridge
[Aug 17 08:34:56] NOTICE[1] cdr_radius.c: Cannot load radiusclient-ng configuration file /etc/radiusclient-ng/radiusclient.conf.
[Aug 17 08:34:56] NOTICE[1] cel_custom.c: No mappings found in cel_custom.conf. Not logging CEL to custom CSVs.
[Aug 17 08:34:56] WARNING[1] cel_pgsql.c: CEL pgsql config file missing global section.
[Aug 17 08:34:56] NOTICE[1] cel_tds.c: cel_tds has no global category, nothing to configure.
[Aug 17 08:34:56] WARNING[1] cel_tds.c: cel_tds module had config problems; declining load
[Aug 17 08:34:56] NOTICE[1] cdr_pgsql.c: cdr_pgsql configuration contains no global section, skipping module load.
[Aug 17 08:34:56] NOTICE[1] cel_radius.c: Cannot load radiusclient-ng configuration file /etc/radiusclient-ng/radiusclient.conf.
[Aug 17 08:34:56] ERROR[1] pbx_dundi.c: Unable to load config dundi.conf
[Aug 17 08:34:56] ERROR[1] chan_unistim.c: Unable to load config unistim.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 1 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 2 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 3 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 4 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 5 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 6 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#Asterisk' at line 8 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 17 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 19 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 26 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allow' at line 30 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 35 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 42 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allow' at line 46 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 52 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 59 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allow' at line 63 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 69 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 76 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#allow' at line 80 of /etc/asterisk/extensions.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 1 of /etc/asterisk/voicemail.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 2 of /etc/asterisk/voicemail.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 3 of /etc/asterisk/voicemail.conf
[Aug 17 08:34:56] WARNING[1] config.c: Unknown directive '#' at line 5 of /etc/asterisk/voicemail.conf
[Aug 17 08:34:56] WARNING[1] app_voicemail.c: Setting 'maxmessage' has been deprecated in favor of 'maxsecs'.
[Aug 17 08:34:56] WARNING[1] res_hep_rtcp.c: res_hep is disabled; declining module load
[Aug 17 08:34:56] WARNING[1] res_hep_pjsip.c: res_hep is disabled; declining module load
[Aug 17 08:34:56] WARNING[1] loader.c: Some non-required modules failed to load.
[Aug 17 08:34:56] ERROR[1] loader.c: chan_skinny declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: res_pjsip_transport_websocket declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cdr_radius declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cel_tds declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cdr_tds declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cdr_pgsql declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cdr_sqlite3_custom declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cel_radius declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: cel_sqlite3_custom declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: pbx_dundi declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: chan_unistim declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: res_hep_rtcp declined to load.
[Aug 17 08:34:56] ERROR[1] loader.c: res_hep_pjsip declined to load.
```

- Ces lignes sont particulierement interressante

>[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '1' lacks type

>[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '100' lacks type

>[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '200' lacks type

>[Aug 17 08:34:56] WARNING[1] chan_sip.c: Section '300' lacks type

J'avais mis le `type` dans les parametres generaux cependants il semble que asterisk n'apprecie pas cela. je vais donc attribuer le `type` a chaque user configuration

apres avoir changer le type un autre message aparait
```
[Aug 17 09:08:24] ERROR[67]: chan_sip.c:17912 register_verify: Peer '300' is trying to register, but not configured as host=dynamic
[Aug 17 09:08:24] NOTICE[67]: chan_sip.c:28938 handle_request_register: Registration from '<sip:300@sip.l2-6.ephec-ti.be;transport=UDP>' failed for '95.182.241.135:35930' - Peer is not supposed to register
[Aug 17 09:08:24] ERROR[67]: chan_sip.c:17912 register_verify: Peer '300' is trying to register, but not configured as host=dynamic
[Aug 17 09:08:24] NOTICE[67]: chan_sip.c:28938 handle_request_register: Registration from '<sip:300@sip.l2-6.ephec-ti.be;transport=UDP>' failed for '95.182.241.135:35930' - Peer is not supposed to register
```
il faut donc configurer le user comme etant dynamic et non static

- Le debug est maintenant terminer et la configuration est valider pour la connection
>[Aug 17 09:11:33] NOTICE[69]: chan_sip.c:24888 handle_response_peerpoke: Peer '300' is now Reachable. (35ms / 2000ms)
![](https://github.com/WassimBouhdid/Projet_Admin2/blob/main/img/Screenshot%202021-08-17%20111603.png)

## Problems with calls
### call drops after 5 seconds
```
[Aug 17 09:34:37] WARNING[68]: chan_sip.c:4119 retrans_pkt: Retransmission timeout reached on transmission o9v5Dn2sRhhnXmGhCQhMtg.. for seqno 2 (Critical Response) -- See https://wiki.asterisk.org/wiki/display/AST/SIP+Retransmissions
Packet timed out after 6400ms with no response
[Aug 17 09:34:37] WARNING[68]: chan_sip.c:4143 retrans_pkt: Hanging up call o9v5Dn2sRhhnXmGhCQhMtg.. - no reply to our critical packet (see https://wiki.asterisk.org/wiki/display/AST/SIP+Retransmissions).
[Aug 17 09:34:51] WARNING[68]: chan_sip.c:4119 retrans_pkt: Retransmission timeout reached on transmission 6lKcBDlGohhBUp65BGurTw.. for seqno 2 (Critical Response) -- See https://wiki.asterisk.org/wiki/display/AST/SIP+Retransmissions
Packet timed out after 6400ms with no response
[Aug 17 09:34:51] WARNING[68]: chan_sip.c:4143 retrans_pkt: Hanging up call 6lKcBDlGohhBUp65BGurTw.. - no reply to our critical packet (see https://wiki.asterisk.org/wiki/display/AST/SIP+Retransmissions).
```

