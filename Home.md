Welcome to the MySQL wiki!

## 记录一些MySQL授权机制

           _Select_priv: Y_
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
 GRANT SELECT, INSERT, UPDATE, DELETE, DROP, REFERENCES, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES, EXECUTE, CREATE VIEW, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE ON `sms`.* TO 'sms'@'10.120.100.%'
``
**## INNODB 的一些参数说明**

* _Innodb_buffer_pool_pages_data: Innodb buffer pool缓存池中包含数据的页的数目，包括脏页。单位是page。_
* _Innodb_buffer_pool_pages_dirty: innodb buffer pool缓存池中脏页的数目。单位是page。_
* _Innodb_buffer_pool_pages_flushed: innodb buffer pool缓存池中刷新页请求的数目。单位是page。_
* _Innodb_buffer_pool_pages_free: innodb buffer pool剩余的页数目。单位是page。_
* _Innodb_buffer_pool_pages_misc: innodb buffer pool缓存池中当前已经被用作管理用途或hash index而不能用作为普通数据页的数目。单位是page。_
* _Innodb_buffer_pool_pages_total: innodb buffer pool的页总数目。单位是page。_
* _Innodb_buffer_pool_read_ahead: 后端预读线程读取到innodb buffer pool的页的数目。单位是page。_
* _Innodb_buffer_pool_read_ahead_evicted: _
* _Innodb_buffer_pool_read_requests: innodb进行逻辑读的数量。单位是次。_
* _Innodb_buffer_pool_reads: 进行逻辑读取时无法从缓冲池中获取而执行单页读取的次数。单位是次。_
* _Innodb_buffer_pool_wait_free: 写入 InnoDB 缓冲池通常在后台进行，但有必要在没有干净页的时候读取或创建页，有必要先等待页被刷新。Innodb的IO线程从数据文件中读取了数据要写入buffer pool的时候，需要等待空闲页的次数。单位是次。_
* _Innodb_buffer_pool_write_requests: 写入 InnoDB 缓冲池的次数。单位是次。_
* _Innodb_data_fsyncs: innodb进行fsync()操作的次数。单位是次。_
* _Innodb_data_pending_fsyncs: innodb当前挂起 fsync() 操作的数量。单位是次。_
* _Innodb_data_pending_reads: innodb当前挂起的读操作数。单位是次。_
* _Innodb_data_pending_writes: inndo当前挂起的写操作数。单位是次。_
* _Innodb_data_read: innodb读取的总数据量。单位是字节。_
* _Innodb_data_reads: innodb数据读取总数。单位是次。_
* _Innodb_data_writes: innodb数据写入总数。单位是次。_
* _Innodb_data_written: innodb写入的总数据量。单位是字节。_
* _Innodb_dblwr_pages_written: innodb已经完成的doublewrite的总页数。单位是page。_
* _Innodb_dblwr_writes: innodb已经完成的doublewrite的总数。单位是次。_
* _Innodb_have_atomic_builtins:_
* _Innodb_log_waits: 因日志缓存太小而必须等待其被写入所造成的等待数。单位是次。_
* _Innodb_log_write_requests: innodb日志写入请求数。单位是次。_
* _Innodb_log_writes: innodb log buffer写入log file的总次数。单位是次。_
* _Innodb_os_log_fsyncs: innodb log buffer进行fsync()的总次数。单位是次。_
* _Innodb_os_log_pending_fsyncs: 当前挂起的 fsync 日志文件数。单位是次。_
* _Innodb_os_log_pending_writes: 当前挂起的写log file的数目。单位是次。_
* _Innodb_os_log_written: 写入日志文件的字节数。单位是字节。_
* _Innodb_page_size: 编译的 InnoDB 页大小 (默认 16KB)。_
* _Innodb_pages_created: innodb总共的页数量。单位是page。_
* _Innodb_pages_read: innodb总共读取的页数量。单位是page。_
* _Innodb_pages_written: innodb总共写入的页数量。单位是page。_
* _Innodb_row_lock_current_waits: innodb当前正在等待行锁的数量。单位是个。_
* _Innodb_row_lock_time: innodb获取行锁的总消耗时间。单位是毫秒。_
* _Innodb_row_lock_time_avg: innodb获取行锁等待的平均时间。单位是毫秒。_
* _Innodb_row_lock_time_max: innodb获取行锁的最大等待时间。单位是毫秒。_
* _Innodb_row_lock_waits: innodb等待获取行锁的次数。单位是次。_
* _Innodb_rows_deleted: 从innodb表中删除的行数。单位是行。_
* _Innodb_rows_inserted: 插入到innodb表中的行数。单位是行。_
* _Innodb_rows_updated: innodb表中更新的行数。单位是行。_
* _Innodb_truncated_status_writes_