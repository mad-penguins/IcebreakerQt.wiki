+ ### Read all

   This method returns all packages of specific user listed on Antarctica server
   
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/pkgs/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`token` |valid access token|
   >
   > Return value:
   > Multi-object JSON response of [Package]()

   > #### C++ wrapper:
   > Method: `QList<Package *> Wrapper::Packages::getAll()`<br>
   > No parameters<br>
   > Return value:
   > [`QList<Package *>`]() (may be empty)

+ ### Read by id

   This method returns package specified by id of specific user which stored on Antarctica server
    
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/pkg/{pkg}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`pkg`   |package id        |
   > |`token` |valid access token|
   >
   > Return value:
   > Single-object JSON response of [Package]()

   > #### C++ wrapper:
   > Method: `Package *Wrapper::Packages::get(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |package id        |
   >
   > Return value:
   > [`Package *`]() or `nullptr` if package not found   

+ ### Read all configs

   This method returns all files that marked as configs of a package specified by id of specific user listed on Antarctica server
   
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/pkg/{token}/configs`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`pkg`   |package id        |
   > |`token` |valid access token|
   >
   > Return value:
   > Multi-object JSON response of [File]()

   > #### C++ wrapper:
   > Method: `QList<File *> Wrapper::Packages::getConfigs(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |package id        |
   >
   > Return value:
   > [`QList<File *>`]() (may be empty)
  
+ ### Upload new

   This method uploads a new package to specific user's storage on Antarctica server
    
   > #### HTTP:
   > Method: POST<br>
   > URL: `http://api.antarctica.com/{user}/pkgs/{token}`
   >
   > URL parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`token` |valid access token|
   >
   > Form parameters:
   > |Name      |Value                            |
   > |----------|---------------------------------|
   > |`id`      |package id (may be 0)            |
   > |`name`    |package name                     |
   > |`repo_id` |repository which package is from |
   >
   > Return value:
   > Created entity response

   > #### C++ wrapper:
   > Method: `int Wrapper::Packages::upload(Package *pkg)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`pkg` |package object    |
   >
   > Return value:
   > Generated package id or `-1` if package wasn't uploaded

+ ### Update an existing object

   This method updates all fields of an existing package in specific user's storage on Antarctica server
    
   > #### HTTP:
   > Method: PUT<br>
   > URL: `http://api.antarctica.com/{user}/pkg/{pkg}/{token}`
   >
   > URL parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`pkg`   |package id        |
   > |`token` |valid access token|
   >
   > Form parameters:
   > |Name      |Value                            |
   > |----------|---------------------------------|
   > |`name`    |package name                     |
   > |`repo_id` |repository which package is from |
   >
   > Return value:
   > [Operation status]() response

   > #### C++ wrapper:
   > Method: `bool Wrapper::Packages::update(Package *pkg)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`pkg` |package object    |
   >
   > Return value:
   > Returns `true` if package was successfully updated or `false` when not
 
+ ### Delete by id

   This method deletes package specified by id _from the Antarctica server_
   
   > #### HTTP:
   > Method: DELETE<br>
   > URL: `http://api.antarctica.com/{user}/pkg/{pkg}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`pkg`   |package id        |
   > |`token` |valid access token|
   >
   > Return value:
   > [Operation status]() JSON response

   > #### C++ wrapper:
   > Method: `bool Wrapper::Packages::remove(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |package id        |
   >
   > Returns `true` if package was successfully deleted or `false` when not

All definitions of wrapper methods can be found in the file [include/api/Wrapper.h](https://github.com/mad-penguins/IcebreakerQt/blob/23f971eeebacf2fe3480115b8fdec9d67b0daaa9/include/api/Wrapper.h).
