一、StartManage类
StartManage类是程序执行的入口类，在系统的application:didFinishLaunchingWithOptions:方法中执行
[StartManage startApplication]方法，
该方法会拷贝本地controller到系统目录下并初始化window的rootcontroller，成功返回yes，程序则启动成功

二、基本数据目录
DOCUMENT_PATH          //所有hybrid 项目需要的布局文件均在该目录下
VIEWCONTROLLER_PATH    //所有viewController的文件都在该目录下
START_PATH             //启动APP的根视图的路径（该viewController在VIEWCONTROLLER_PATH目录下）
VIEW_PATH              //所有自定义view的文件都在该目录下
IMAGE_PATH             //所有本地图片资源目录
DATA_PATH              //本地数据缓存目录（request请求缓存目录）

三、路径数据转换
eg. [StartManage readFilePath:START_PATH fileName:nil]
//return NSDictionary
将路径下的文件转换成引擎数据


