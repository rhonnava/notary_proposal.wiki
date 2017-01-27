Proposal: Storing keys in PKCS11 device 
==========================================


TL;DR Storing root keys in hardware is much safer.

----------

Table of Contents
----------
[TOC]



Background
-------------

Currently in Nortary Signer, the signing keys are maintained in memory or are wrapped using password and the cipher text is persisted in a MySQL database. 

However, the password used to AES wrap the private keys is also maintained on the same the same node as an environment variable. 

If using the MySQL DB to persist the cipher text, then the storage configruation looks as follows:

```
"storage": {
	"backend": "mysql",
	"db_url": "user:pass@tcp(notarymysql:3306)/databasename?parseTime=true",
	"default_alias": "passwordalias1"
}

```
 - The default_alias field has a value which when concatenated with a string 'NOTARY_SIGNER\_' as 'NOTARY_SIGNER_<DEFAULT_ALIAS_VALUE>' gives the name of the environment varialbe that Notary signer looks for.
 - The Value of this environment variable contains the passphrase used to wrap the private keys and store in the MySQL database.   



Problem Statement
-------------
The above way of protecting private keys is called security by obscurity. The problem with this method is that the private keys on the signer are as secure as the environment variable. Infact, the whole update framework is as secure as this environment variable.





Solution
-------------
Proposed Flow
![Proposed flow](https://github.com/rhonnava/notary_proposal/blob/master/NewFlow.png)