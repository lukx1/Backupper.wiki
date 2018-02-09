```js
{
	'idOfDaemon': 'guessWhat',
	'odkud':
	{
		'typ': 'db/localf',
		'data':'connString/path'
	},
	'kam':
	[
		{
			'typ': 'localOrNetDisc/ftp[sftp]',
			'data':
			{
				'location': 'path/address',
				//if FTP
				'protocol': 'xxx',
				//if FTP/SFTP
				'loginType': 'anonym/normal/account',
				'username': 'null/X',
				'password': 'null/X',
				'account': 'null/X'
			}
		},
		//REPEAT
	],
	'backupType': 'full/diff/increment',
	'expiration': 
	{
		'initDate': 'someDate',
		'type': 'olderThenX/afterXbackups/none/everyXdaysSinceInitDate',
		'value': 'someUINT32'
	},
	'howOftenToBackup':
	{
		'initDate': 'someDate',
		'ifPeriodical': 'yes/no',
		'type': 'preciseDate/everyXDaysSinceInitDate'
	}
	'validFrom': '',
	'validTo': '',
	'preScript': 'SCRIPT',
	'postScript': 'SCRIPT'
}
```