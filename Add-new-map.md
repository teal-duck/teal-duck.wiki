Maps in Quackers are saved in the .tmx format. These can be generated for you by using the graphical program Tiled, available here. 
http://www.mapeditor.org/

Your map should include 3 layers - Floor, Wall and Collidable. Wall tiles appear above Floor tiles, and Collidable tiles are not visible by themselves, so should be aligned with walls so as not to confuse players.

Entities are placed as objects on the map, showing their spawn position on the map. These should be given names and types relating to their purpose - the player should have name and type "Player", enemies should have name and type "Enemy", etc. There is no requirement for unique names.

Enemies will by default use the randomly generated search patterns. If you want an enemy to patrol in a pre-defined pattern, a Line Object should be created, starting on the enemy's spawn position and returning to the same position. This Line Object should be given a unique name and type "PatrolRoute". Right-click the patrolling enemy, add property 'patrolRoute', and provide the name of the previously created Line Object as a parameter. The enemy should then follow the created route.

|Object name | Purpose |
|------------|---------|
|Player	| Provides player spawn location|
|Enemy	| Provides enemy spawn location|
|Goal	| Provides location of one possible goal location. If there is more than one Goal, the game will randomly select one to be loaded into the game.|
|Light	| Point light at given location|
|AmmoPickup	| Provides location of an ammo pickup in game. Optionally takes property amount to override default ammo regencount.|
|HealthPickup	| Provides location of an health pickup in game. Optionally takes property amount to override default health regen count.|
