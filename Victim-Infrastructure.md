## Victim Infrastructure

The victim infrastructure contains several Windows-based resources in a Windows domain, mimicking a small production deployment. The infrastructure contains the following servers: 
* Domain Controller: Windows Server 2016 
* Member Server: Windows Server 2016

The windows domain is configured to mimick a production domain and is set up with the following parameters:
* Domain name: __atomic-attack.lab__
* DNS: Domain Controller (conditional forward to AWS DNS)
* NTP: AWS Time Service pre-configured in Windows AMI (Currently in UTC timezone)
* Features: RSAT AD Admin Centre, AD Domain Services, DNS Server

Domain Controller information:
* Hostname: win-dc.atomic-attack.lab
* IP: 10.0.2.5

Member Server information: 
* Hostname: win-ms.atomic-attack.lab
* 10.0.2.6

Domain users:
* (DA) atomic-attack\Administrator | Atom1cAtt&ckLab
* atomic-attack\ansible | deployment_user_01234
* atomic-attack\maveric | I feel the need3!
* atomic-attack\goose | the need for speed3!