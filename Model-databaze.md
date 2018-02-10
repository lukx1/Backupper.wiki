main database:

tbDaemons
	//daemonem generovane guid
	guid
	//nameOfPC a OS jsou informativni pro admina
	nameOfPC
	OS
	//kdy naposledy daemon zadal o konfigy
	timeStampOfLastContact

//mohly by byt na serveru check ktery by denne mazal expirovane konfigurace
tbConfigs
	id
	daemonGuid
	timeStamp
	zbytekNastaveniJakoJson

tbAdmins
	id
	username
	password

tbLogs
	id
	daemonGuid
	type {success/error}
	timeStamp
	message