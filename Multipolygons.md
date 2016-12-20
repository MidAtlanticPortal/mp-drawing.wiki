### Gitter conversation  
#### Raven room
**12.20.2016** @ 9:44am  

> After 5 hours of sorting through the maze of MARCO migrations I was able to prove that the change that took me half an hour (or less) to write works to support multi-polygon drawing  
<img src="https://files.gitter.im/Ecotrust/raven/Auk2/marco_multi.png" width="200">  
*@rhodges*   

_____   

> and 1.7 moves away from South doesn’t it  
*@dnseminara*  
  
_____  

> Django migrations (yes, 1.7) don't recognize those, so when you tell the project to 'migrate' it views all of those modules of having no migrations to worry about, and assumes the current DB matches the schema in models.py  

> So if you change models.py before explicitly running migration on a module, it overwrites the initial migration without trying to actually change the db and then you can't get migration to update your DB schema. The scary thing is we're going to have to delete all of the old South migration files on all modules and just hope that that doesn't totally bork production.  
*@rhodges*  

 