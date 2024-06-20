# > Active Directory - Setup gMSA

_PS = Powershell command_

**Required to obtain the cmdlets**
```
PS: Add-WindowsFeature rsat-ad-powershell

PS: Import-Module active directory
```

Need to create KDS rootkey for microsoft group distribution service

10 hour delay -- (use _-EffectiveImmediately_ or _-Effectivetime_ to bypass delay)
```
PS: Add-KdsRootKey

PS: New-ADServiceAccount -name {service account name} -DNSHostName {Host name for DNS resolution} -PrincipalsAllowedToRetrieveManagedPassword "Security group that can use the account"
```
**Install service account**

On the machine you intend to use the service account
```
PS: Install-ADServiceAccount -Identity {name of service account}
```

**Test service account**
```
PS: Test-ADServiceAccount -Identity "name of service account"
```

## **Extra Info**

[Tutorial video](https://www.youtube.com/watch?v=ZS4vufyKEHo)

[Imanami tutorial](https://support.imanami.com/knowledgebase/article/KA-01145/en-us)

[Itconnect tutorial](https://itconnect.uw.edu/tools-services-support/it-systems-infrastructure/msinf/ous/guide/gmsa/)

***

***
