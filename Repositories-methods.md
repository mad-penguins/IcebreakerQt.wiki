+ ### Read all

   This method returns all repositories of specific user listed on Antarctica server
   
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/repos/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`token` |valid access token|
   >
   > Return value:
   > Multi-object JSON response of [Repository]()

   > #### C++ wrapper:
   > Method: `QList<Repository *> Wrapper::Repositories::getAll()`<br>
   > No parameters<br>
   > Return value:
   > [`QList<Repository *>`]() (may be empty)

+ ### Read by id

   This method returns repository specified by id of specific user which stored on Antarctica server
    
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/repo/{repo}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`repo`  |repository id     |
   > |`token` |valid access token|
   >
   > Return value:
   > Single-object JSON response of [Repository]()

   > #### C++ wrapper:
   > Method: `Repository *Wrapper::Repositories::get(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |repository id     |
   >
   > Return value:
   > [`Repository *`]() or `nullptr` if repository not found   

+ ### Upload new

   This method uploads a new repository to specific user's storage on Antarctica server
    
   > #### HTTP:
   > Method: POST<br>
   > URL: `http://api.antarctica.com/{user}/repos/{token}`
   >
   > URL parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`token` |valid access token|
   >
   > Form parameters:
   > |Name      |Value                                       |
   > |----------|--------------------------------------------|
   > |`id`      |repository id (may be 0)                    |
   > |`name`    |repository source                           |
   > |`manager` |package manager that handles the repository |
   > Return value:
   > Created entity response

   > #### C++ wrapper:
   > Method: `int Wrapper::Repositories::upload(Repository *repo)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`repo`|repository object |
   >
   > Return value:
   > Generated repository id or `-1` if repository wasn't uploaded

+ ### Update an existing object

   This method updates all fields of an existing repository in specific user's storage on Antarctica server
    
   > #### HTTP:
   > Method: PUT<br>
   > URL: `http://api.antarctica.com/{user}/repo/{repo}/{token}`
   >
   > URL parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`repo`  |repository id     |
   > |`token` |valid access token|
   >
   > Form parameters:
   > |Name      |Value                            |
   > |----------|--------------------------------------------|
   > |`name`    |repository name                             |
   > |`url`     |repository source                           |
   > |`manager` |package manager that handles the repository |
   >
   > Return value:
   > [Operation status]() response

   > #### C++ wrapper:
   > Method: `bool Wrapper::Repositories::update(Repository *repo)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`repo`|repository object |
   >
   > Return value:
   > Returns `true` if repository was successfully updated or `false` when not
 
+ ### Delete by id

   This method deletes repository specified by id _from the Antarctica server_
   
   > #### HTTP:
   > Method: DELETE<br>
   > URL: `http://api.antarctica.com/{user}/repo/{repo}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`repo`  |reposotiry id     |
   > |`token` |valid access token|
   >
   > Return value:
   > [Operation status]() JSON response

   > #### C++ wrapper:
   > Method: `bool Wrapper::Repositories::remove(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |repository id     |
   >
   > Returns `true` if repository was successfully deleted or `false` when not

All definitions of wrapper methods can be found in the file [include/api/Wrapper.h](https://github.com/mad-penguins/IcebreakerQt/blob/23f971eeebacf2fe3480115b8fdec9d67b0daaa9/include/api/Wrapper.h).
