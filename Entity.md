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

-  IUpdateViewEntity
如果需要将UnsafeECS 中的Entity 的位置于旋转属性同步到Unity 中的Entity ，需要继承自IUpdateViewEntity接口，参考代码 CodeGen_UpdateViewStateSystem.cs

-  IBindViewEntity
如果希望能够以GameObject 的形式 绑定相关的Entity,这样方便挂接特效等一些View 层的脚本，可以继承自IBindViewEntity 接口，参考代码 CodeGen_EntityView.cs
![Screen Shot 2019-11-15 at 1.01.13 PM.png](https://upload-images.jianshu.io/upload_images/11593954-d604b2d2a84b8c03.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- //TODO
