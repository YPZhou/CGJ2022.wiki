# CGJ 2022 开发说明

#### Git 操作
* 仅由程序负责向Git目录推送改动，包括代码，美术及音乐资产。
* 一般情况下，只有Assets目录会发生改动，其他项目设置不应被随意修改。在创建Commit前，应检查所有被修改的文件，确保Commit中只包含Assets目录下的文件。其他目录下的文件应该从Commit中排除，或直接撤销更改。
* 每位程序会负责修改项目的不同模块，尽可能减少因修改同一个文件而导致合并冲突。

#### 项目结构
  * Assets目录下包含Plugins, Prefabs, Resources, Scenes, 以及Scripts等5个文件夹，项目文件按类型存放在指定文件夹中。
    * Plugins文件夹存放 **[BitButter CORE V2框架](http://gitee.com/zhouyunpeng/bitbutter_core_v2)** 的dll文件，及其他需要导入项目的第三方库文件；
    * Prefabs文件夹存放项目的所有预制体，当预制体数量较多时，可以在Prefabs文件夹中创建子文件夹；
    * Resources文件夹存放项目的所有美术与音乐资产；
    * Scenes文件夹存放项目的场景文件，SampleScene仅用于提供开发示例，在实际开发时会使用全新的场景文件；
    * Scripts文件夹存放项目的所有代码文件，Scripts文件夹下通常会创建子文件夹分类存放代码文件。

#### 模块划分
  * 项目的代码及资产可大致分为静态与动态2部分。静态部分是指在游戏运行过程中不会创建或删除GameObject，相对固定的部分，例如背景图片，各种管理器代码等。动态部分是指需要在游戏运行过程中进行GameObject创建与删除的部分，例如玩家手牌，场景中的士兵等。动态部分的底层逻辑由 **[BitButter CORE V2框架](http://gitee.com/zhouyunpeng/bitbutter_core_v2)** 实现。
  * 项目的动态部分可分为数据Data，视图View，场景管理SceneManagement，以及预制体Prefab等4个模块。

##### 数据模块
  * 数据模块负责实现游戏核心逻辑的后端数据部分。注意数据模块与视图模块分离，举例来说数据模块会实现角色的生命值改变，但不会实现生命值的显示，生命值的显示及变化时的各类效果由视图模块负责。
  * 编写数据模块主要包括编写BaseObject的各种子类，可参考项目中Assets/Scripts文件夹下的TestObject类，BaseObject基类由BitButter CORE V2框架实现。
  * 数据模块中对游戏数据的操作行为采用面向对象方式实现，即各数据类需要提供数据操作接口供其他数据类调用。
  * 数据模块使用BitButter CORE V2框架的ObjectFactory单例类作为对象容器，通过ObjectFactory的Query方法查询符合条件的数据对象，通常各数据类中不需要额外维护其他数据类的引用。

##### 视图模块
  * 视图模块负责实现游戏核心逻辑的前端展示及交互部分，例如根据当前生命值数据更新画面上展示的生命值。
  * 如果游戏仅支持键盘操作，则交互部分可以在静态部分的一个全局代码中实现，而无需在视图模块中额外编写游戏交互逻辑。如果游戏需要支持鼠标点击单独的游戏物体，如单击选中场景中的士兵，则需要在视图模块中实现鼠标的点击交互逻辑。
  * 编写视图模块主要包括编写BaseViewObject的各种子类，可参考项目中Assets/Scripts/View文件夹下的BaseViewObject类及TestViewObject类。
  * BaseViewObject继承自MonoBehaviour，BaseViewObject的子类需要被添加到预制体上以实现对预制体的操作。

##### 场景管理模块
  * 场景管理模块的主要功能已经完成，参看Assets/Scripts/SceneManagement文件夹下的SceneManagement类。
  * 场景管理模块负责监听ObjectFactory的变化，并自动向场景中添加或从场景删除对应的GameObject对象。
  * SceneManagement类继承自MonoBehaviour，需要在一开始就被添加到场景中的某个GameObject上，并且需要在Inspector面板中添加项目中所有被动态管理的预制体。
  * 在SceneManagement类的SetupSceneMappings方法中调用AddSceneMapping方法添加场景映射，将1个数据模块中实现的BaseObject子类映射到对应的预制体。
  * 场景的变化可以发生在任何代码中，主要形式为通过ObjectFactory添加或删除在数据模块中实现的BaseObject子类，可参考项目中Assets/Scripts文件夹下的Test类。

##### 预制体
  * 预制体是游戏动态部分的模板，通常需要添加1个视图模块中实现的BaseViewObject子类作为控制脚本，可参考项目中Assets/Prefabs文件夹下的TestViewObject预制体。
  * 预制体应实现展示单个动态GameObject所需的所有可视元素，如Sprite图片，UI元素等。由BaseViewObject子类负责查询并操作这些可视元素。

#### 声音管理器
  * 声音管理器的主要功能已经完成，参看Assets/Scripts/SoundManagement文件夹下的SoundManagement类。
  * 声音管理器提供播放声音及设置音量的全局静态接口，这些接口可以在任何代码中直接调用，代码中不需要额外维护声音管理器的引用，参看Assets/Scripts文件夹下的Test类。
  * SoundManagement类继承自MonoBehaviour，需要在一开始就被添加到场景中的某个GameObject上。在该GameObject上，或其子GameObject上添加Audio Source组件，声音管理器会自动检测到这些Audio Source并创建索引。可以创建多个子GameObject，并在每个子GameObject添加不同类型的Audio Source组件，以更好地管理项目中的声音。
  * 注意声音的设置需要在各Audio Source组件中完成，声音管理器不提供Audio Source组件设置的接口。
