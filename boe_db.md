Hi BOE Team,

The DBA recently changed the password for the database account used by our DEV BusinessObjects reports. Since then, reports using the connection below fail on refresh with an "invalid login" error.

Details:
- Environment: DEV
- Connection: ENTITY_CONNECTION
- Repository path: Connections > ALS-ENTITY-BOE
- Example report: cnt_eview_TERRQ (Web Intelligence, Free-Hand SQL)

The password is saved on the connection object in the BOE repository, so it has to be updated there by someone with Edit rights on the connection. We can't do it from our side: BI Launch Pad has no option to change connection credentials, and we don't have Information Design Tool installed or edit rights on this connection.

Could you please update the password on ENTITY_CONNECTION (Information Design Tool > Repository Resources > Connections > ALS-ENTITY-BOE > Edit Connection) and confirm that Test Connection succeeds? Please get the new password directly from [DBA name / DBA team] rather than over email.

If the test still fails with the new password, the database account may have been locked by the failed refreshes, and the DBA will need to unlock it.

Once it's updated, I'll refresh the report to confirm everything is working. Any scheduled reports on this connection should pick up the change automatically.

Thanks for your help,
[Your name]
