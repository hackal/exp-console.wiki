# Storage explanation
We will just go trough the important object's function and explain what is doing what.

### getApiDomains ( )
Get all api domains, we use for tracking. <br>
__returns Promise__

### addDomains ( list )
__list -  Array or Object - domains to add__<br>
Add some domains to the list we track. Sometimes it is necessary to restart Chrome in order to reload settings.<br>
__returns undefined__

### setDomains ( list )
__list -  Array or Object - domains__<br>
Override all domains. Sometimes it is necessary to restart Chrome in order to reload settings.<br>
__returns undefined__

### deleteDomains ( list )
__list -  Array or Object - domains to delete__<br>
Delete some domains. Sometimes it is necessary to restart Chrome in order to reload settings.<br>
__returns undefined__

### getCompanies (  )
Get companies info. Only those companies which you have access to will be loaded.<br>
__returns Promise__

### getCompanyById ( id )
__id - Number - company id__<br>
self-explanatory<br>
__returns Promise__

### updateSettings ( settings, callback )
__settings - Object - containing all settings for update__<br>
__callback - function - yeah__<br>
Updates only those settings mentioned in setting object then calls callback that can be used for refreshing settings.<br>
__returns undefined__

