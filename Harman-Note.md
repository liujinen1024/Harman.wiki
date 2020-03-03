## **拉代码流程**
1.进入P4V  
2.进入CoC_Navigation -> Advanced -> Nav2020 -> platform -> NavEngine -> Release -> P006 -> config -> engine -> p4sm  
3.在本地创建文件夹命名和 p4sm下的文件尽量保持一致  
4.右键文件（head （windows） 和 linux）版本，选择create client(s) only 输入“-r 本地文件夹路径”  
5.打开workspaces 选择创建好的工作空间  
6.再次选择p4sm下的文件 ，右键点击"Sync To Head Revision(user depot)"开始同步代码  


## **代码编译流程**
1.进入文件夹 如：P006  
2.点击buildcentral.bat  
3.进入后选择session和配置路径paths  build中workspace和workspace type勾选  



## **mocca测试流程**
1.打开testHMI vs attach to process  
2.打开mocca选择window -> perspectives -> other -> JDSI Workbench perspective  
3.点击右侧hbsi->选择api-> nav -> engine -> di -> 对应hbsi文件   填写role name:"LocationInputEngine"  
4.右键点击右侧出现文件（LocationInputEngine.DNAVILocationInput V）选择 Dynamic Proxy  
5.选择register component,开始测试  


## **修改代码流程**
1.将要修改的代码在P4V上checkout到新建的Pending List  
2.修改完之后本地编译测试通过  
3.创建codeReview meeting  
4.创建crucible  
*  改目录-tool/Precom tool/changes preferences 的lint includes:为work space的根目录  
*  右键pending list->generate SCA report  
*  在submit代码之前必须在Jenkins上编译通过  
*  成功之后右键pending list->Submit a diff patch to review  
5.code review 完成之后，sumbit代码  

## **merge changeList流程**
1. 在p4v上创建worksapce ，目标分支的workspace,并切换过去
1. p4v-> view -> Submitted  找到提交的历史
1. 右键选择 merge/integrated Using Submitted changeList
1. 选择using branch mapping
1. 选择源分支和目标分支 选择merge
1. 在pending中选择文件 resolve  
1. 在beyondcompare中 左边为原版本 右边为改动的版本  中间是要merge过去的分支版本
1. NavEngine_Development_Default_engine_head.p4sm

## **ticket 流程**
https://docs.google.com/spreadsheets/d/1cUhmgpUXJtr5sqB5BHkhC85jmTiOpLyWcK8dP9wf37E/edit#gid=1420557711
(regect)  
1.分析原因填写note并post  
2.填写categorizing,note中复制1.note中的内容 连姓名日期。  
3.回到elvis首页 选中ticket，actions->export->All/select to TAB file,打开复制第二行  
4.打开看板复制在最后，更改Effort out in 和status  


## **NDSlib**
* nds表中最后一个表 sqlite_stat1描述了每一个表的含义
* 国家信息 城市信息 等依次在sliCriterionAtable sliCriterionBtable sliCriterionCtable 


## **代码BEBUG**
将exe/imp/*.pdb文件拷贝到 targetbin下


## **格式化代码**
* VScode中  shift + Alt + F
* ticket集成流程


## **ticket处理**
### 1. Handover  
   * back to categoring from processing
   * note in categorizing
   * change component to destination domain
   * change functional group
   * fill DB version - observed in trace files

### 2. Normal	
   * check note in reference ticket
	* check note in categorizing
	* check in history
	* fill Subcomponent
	* switch to Processing 
	* fill Fix planned date - check expired date
	* note each 2 days
	* fill in key/important logs in note
	* relevant trace files. DB version
	* note crucible URL
	* attach validation screen shots
	* fill Cause of problem
	* fill CL - release branch + DD
	* fill root cause analysis for release branch
	* push to 2010_integration
### 3. Reject as double	
   * If there is a similiar ticket in processing
   * fill the duplicated Elvis number
### 4. Reject	
   * No valid trace files  
   * expected behavior  
   * call stack traces - reset issue
### 5. Not reproducible	
   * check how it was fix and fill in note  
   * act like normal ticket and push to integration

## **Jira**
1. start progress
2. update comments each 2 days
3. attach schreen shots to show the results
4. fill crucible URL
5. fill CL
6. Resolve Issue

## **Crucible**
1. tile = CL + summary
2. CL is shelved for each iterations
3. all comments should be answered

## **ticket版本**
在step->categorizing中 fix planned in version 中的版本
* 0720(2020 年7月) 代表 P006 - MGU18
* 0320 代表P006C MGU18
* 1119 代表 P006C MGU18  
* 优先级依次递增



## **Adapter console 调试**
配置Adapter 的 engine
mp\nav\adapter\genivi\prj\mgu\appconfigs\config\win32\nav_db.ini 

