- 1.成员可以使用你定义的Componet
- 1.成员也可以使用内置的Components

    - Animator //TODO
    - CollisionAgent //TODO
    - NavMeshAgent //TODO
    - Prefab //含有一个ID 用于标志相应的资源索引
    - Transform2D
    - Transform3D

```
    [EntityCount(2)]
    public partial class BoidObstacle :IEntity,IBindViewEntity,IUpdateViewEntity{
        public Transform3D Transform;
        public Prefab Prefab;
        public PlayerData Player;
        public SkillData Skill;
        public MoveData Move;
        public BoidObstacleTag Tag;
    }
```
