Welcome to the MySQL wiki!

记录一些MySQL授权机制

   _        Select_priv: Y_
           _Insert_priv: Y_
           _Update_priv: Y_
           _Delete_priv: Y_
           _Create_priv: Y_
             _Drop_priv: Y_
           _Reload_priv: Y_
         _Shutdown_priv: Y_
          _Process_priv: Y_
             _File_priv: Y_
            _Grant_priv: Y_
       _References_priv: Y_
            _Index_priv: Y_
            _Alter_priv: Y_
          _Show_db_priv: Y_
            _Super_priv: Y_
 _Create_tmp_table_priv: Y_
      _Lock_tables_priv: Y_
          _Execute_priv: Y_
       _Repl_slave_priv: Y_
      _Repl_client_priv: Y_
      _Create_view_priv: Y_
        _Show_view_priv: Y_
   _Create_routine_priv: Y_
    _Alter_routine_priv: Y_
      _Create_user_priv: Y_
            _Event_priv: Y_
          _Trigger_priv: Y_
_Create_tablespace_priv: Y_
          _Profile_priv: Y_


	第一组：指定符适用于数据库、表和列
		ALTER 修改表和索引
		CREATE 创建数据库和表
		DELETE 删除表中已有的记录
		DROP 删除数据库和表
		INDEX 创建或抛弃索引
		INSERT 向表中插入新行
		REFERENCE 未用
		SELECT 检索表中的记录
		UPDATE 修改现存表记录
		第二组：指定数据库数管理权限
		FILE 读或写服务器上的文件
		PROCESS 查看服务器中执行的线程信息或杀死线程
		RELOAD 重载授权表或清空日志、主机缓存或表缓存
		SHUTDOWN 关闭服务器
		第三组权限特殊：ALL意味着“所有权限”，UASGE意味着无权限，即创建用户，但不授予权限
		ALL 所有；ALL PRIVILEGES“所有权限”  
		USAGE 特殊的“无权限”权限
