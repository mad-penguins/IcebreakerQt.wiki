+ ### Read all

   This method returns all files of specific user listed on Antarctica server (without files' contents)
   
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/files/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`token` |valid access token|
   >
   > Return value:
   > Multi-object JSON response of [File]()

   > #### C++ wrapper:
   > Method: `QList<File*> Wrapper::Files::getAll()`<br>
   > No parameters<br>
   > Return value:
   > [`QList<File *>`]() (may be empty)

+ ### Read by id

   This method returns file specified by id of specific user which stored on Antarctica server (without contents)
    
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/file/{file}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`file`  |file id           |
   > |`token` |valid access token|
   >
   > Return value:
   > Single-object JSON response of [File]()

   > #### C++ wrapper:
   > Method: `File *Wrapper::Files::get(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |file id           |
   >
   > Return value:
   > [`File *`]() or `nullptr` if file not found

+ ### Get file contents by id

   This method returns file contents specified by id of specific user which stored on Antarctica server
    
   > #### HTTP:
   > Method: GET<br>
   > URL: `http://api.antarctica.com/{user}/file/{file}/content/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`file`  |file id           |
   > |`token` |valid access token|
   >
   > Return value:
   > Single-object JSON response of [File]()

   > #### C++ wrapper:
   > Method: `QByteArray Wrapper::Files::getContent(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |file id           |
   >
   > Return value:
   > [`QByteArray`](https://doc.qt.io/qt-5/qbytearray.html) (may be empty)

 
+ ### Delete by id

   This method deletes  file specified by id _from the Antarctica server_
   
   > #### HTTP:
   > Method: DELETE<br>
   > URL: `http://api.antarctica.com/{user}/file/{file}/{token}`
   >
   > Parameters:
   > |Name    |Value             |
   > |--------|------------------|
   > |`user`  |user id           |
   > |`file`  |file id           |
   > |`token` |valid access token|
   >
   > Return value:
   > [Operation status]() JSON response

   > #### C++ wrapper:
   > Method: `bool Wrapper::Files::remove(int id)`<br>
   >
   > Parameters:
   > |Name  |Value             |
   > |------|------------------|
   > |`id`  |file id           |
   >
   > Returns `true` if file was successfully deleted or `false` when not

All definitions of wrapper methods can be found in the file [include/api/Wrapper.h](https://github.com/mad-penguins/IcebreakerQt/blob/23f971eeebacf2fe3480115b8fdec9d67b0daaa9/include/api/Wrapper.h).
