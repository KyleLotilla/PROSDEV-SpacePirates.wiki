## Creating a `Level`
A `Level` can be created by simply Right-clicking on the project window and navigating **Create -> ScriptableObjects -> Level**
![image](https://user-images.githubusercontent.com/44867791/130386064-72b65789-a48e-4210-a225-465ea64be7ab.png)
## Editing a `Level`
After creating a `Level`, you can edit the `Level` by clicking on it and editing its properties in the Inspector tab
![image](https://i.ibb.co/sFyr171/newLevel.png)
### Editing an `Encounter`
In the Inspector tab, you add encounters by simply changing the size of `Encounters` in the Inspector tab. It will create empty Encounters.
![image](https://i.ibb.co/dW9z6CN/encounter-Editing2.png)  
An `Encounter` has the following properties:
- `Initial Strength` \- The initial strength value the encounter starts with. No need to set this if strength is not used.
- `Max Strength` \- The max strength value the encounter ends with. No need to set this if strength is not used.
- `Enemy Spawns` \- The list of enemies that will spawn in the game. Each entry contains data for spawning an enemy. 
#### Editing Enemy Spawns (or Adding Enemies)
In the Inspector tab, you add encounters by simply changing the size of `Enemy Spawns` in the Inspector tab. It will create empty `EnemySpawnInstances`.
![image](https://i.ibb.co/ZWjRq7X/encounter-Editing.png)  
Each `EnemySpawnInstance` has the following information:
- `Enemy` \- The enemy that will spawn. The enemies listed are taken from the `EnemyDatabase` located at **Assets/Game/EnemySpawn/ScriptableObjects/EnemyDatabase.asset**. **Do note that the enemy will change if the enemy selected was reordered or removed in the `EnemyDatabase`.**
- `Spawn Time` \- The amount of time the enemy spawn after the encounter has started.
- `Spawn Position` \- The **absolute** position in the game that enemy will spawn in.
- `Spawn Rotation` \- The rotation the enemy will spawn with
### Editing the `Boss`
Under the `Boss` property, you can edit the spawn information needed for the boss of the level.
![image](https://i.ibb.co/dsNh0PN/boss-Properties.png)   
The `Boss` property has the following properties:
- `Boss` \- The boss will spawn in the level. The bosses listed are taken from the `BossDatabase` located at **Assets/Game/BossSystem/ScriptableObjects/BossDatabase.asset**. **Do note that the boss will change if the enemy selected was reordered or removed in the `boss`.**
- `Spawn Position` \- The **absolute** position in the game that boss will spawn in.
- `Spawn Rotation` \- The rotation the boss will spawn with
## Testing a `Level`/`Encounter`/`Boss`
The `Level Test` window can be opened by navigating **Level Editor -> Level Test** in the unity toolbar.
![image](https://user-images.githubusercontent.com/44867791/130387597-225a24a4-7f25-4690-9100-1a51216460c0.png)  
Afterwards, it will show a window that will allow you to select a `Level` and test it.  
![image](https://i.ibb.co/rx9sdkf/level-Test.png)    
Alternatively, you could test for a single encounter instead by selecting the "Encounter Test" tab.  
![image](https://i.ibb.co/QJ5TfvH/encounter-Test.png)   
Also, you could just test the boss by selecting the "Boss Test" tab.  
![image](https://i.ibb.co/QJVKRVL/bossTest.png)  
Once you click on "Test", Unity will load a scene with the selected level/encounter/boss.
![image](https://user-images.githubusercontent.com/44867791/130387873-b32711fd-96e4-4f61-9daa-b4aaf3ed6f0c.png)  
