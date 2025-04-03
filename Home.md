Welcome to the ObjectPoolManager wiki!

# How to  run example project .

 1.  Buy plugins "Object (Actor) Pool Manager", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "ObjectPoolManager" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "ObjectPoolManager" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/e731ca9e-0d2b-48ed-aa78-61a6af0f193b)

# Object Pool Function 

![企业微信截图_20250403211605](https://github.com/user-attachments/assets/7b6bdcf0-1dbe-4365-82db-98e10279a24f)

 1. Object Pool Function : 

        * GetObjectFromPool : Spawn Actor correspond Pool Function Name 
        * RecycleObjectToPool : Destroy Actor correspond Pool Function Name

  2. Actor Pool Function : 

        * GetActorFromPool : Spawn Actor correspond Pool Function Name 
        * RecycleActorToPool : Destroy Actor correspond Pool Function Name

  3. Other Function: 

        * IsExistActorWithPool 
        * Clear Pool

# Blueprint Actor Object Pool Calling Steps

![企业微信截图_20250403222940](https://github.com/user-attachments/assets/b4cf7a0e-0237-4068-b194-80dc4ffc9032)

# C++ Actor object pool calling steps

![image](https://github.com/user-attachments/assets/64786b14-3d3e-4557-8e72-30ab9ad13033)

![image](https://github.com/user-attachments/assets/abb63ec6-222e-4a7b-a2ea-50cf31eacb89)

Pool Spawn Actor:

`UPoolLibrary::GetActorFromPool(World,ProjectileClass,SpawnTransform,Character,Character);`

Pool Recycle Actor:

`UPoolLibrary::RecycleActorToPool(this);`

[Youtube](https://youtu.be/nFW4f4tYmHQ)