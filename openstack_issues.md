## issues【ocata】
<!-- vim-markdown-toc GFM -->
* [1 计算节点](#1-计算节点)
    * [1.1 计算节点的 neutron 报错](#11-计算节点的-neutron-报错)
        * [1.1.1 出错场景](#111-出错场景)
    * [1.2 计算节点的 nova 报错](#12-计算节点的-nova-报错)
        * [1.2.1 错误日志](#121-错误日志)
        * [1.2.2 分析](#122-分析)
* [2 界面](#2-界面)
    * [2.1 创建实例时创建新卷失败问题](#21-创建实例时创建新卷失败问题)

<!-- vim-markdown-toc -->
## 1 虚拟机使用

[挂起/关闭实例时，neutron 和 nova 中有错误日志](https://github.com/BillWang139967/openstack_install/issues/3)

## 2 界面
### 2.1 创建实例时创建新卷失败问题

```
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server [req-6a40ea9d-53cf-47af-98c2-8a3a0ffb0926 4fbbc04387104728ace24fae7df970a1 367aa003a97349ba8fcd54de4a24185b - default default] Exception during message handling
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server Traceback (most recent call last):
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/server.py", line 155, in _process_incoming
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     res = self.dispatcher.dispatch(message)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/dispatcher.py", line 222, in dispatch
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     return self._do_dispatch(endpoint, method, ctxt, args)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/oslo_messaging/rpc/dispatcher.py", line 192, in _do_dispatch
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     result = func(ctxt, **new_args)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "<string>", line 2, in create_volume
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/objects/cleanable.py", line 207, in wrapper
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     result = f(*args, **kwargs)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/volume/manager.py", line 654, in create_volume
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     _run_flow()
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/volume/manager.py", line 646, in _run_flow
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     flow_engine.run()
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/taskflow/engines/action_engine/engine.py", line 247, in run
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     for _state in self.run_iter(timeout=timeout):
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/taskflow/engines/action_engine/engine.py", line 340, in run_iter
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     failure.Failure.reraise_if_any(er_failures)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/taskflow/types/failure.py", line 336, in reraise_if_any
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     failures[0].reraise()
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/taskflow/types/failure.py", line 343, in reraise
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     six.reraise(*self._exc_info)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/taskflow/engines/action_engine/executor.py", line 53, in _execute_task
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     result = task.execute(**arguments)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/volume/flows/manager/create_volume.py", line 902, in execute
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     **volume_spec)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/volume/flows/manager/create_volume.py", line 807, in _create_from_image
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     image_meta['size'], image_id)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server   File "/usr/lib/python2.7/site-packages/cinder/image/image_utils.py", line 493, in check_available_space
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server     raise exception.ImageUnacceptable(image_id=image_id, reason=msg)
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server ImageUnacceptable: Image 558f7df1-cfa2-4a83-8adf-7eae862cea0c is unacceptable: There is no space to convert image. Requested: 7836008448, available: 3849760768
2017-10-23 22:00:54.889 7998 ERROR oslo_messaging.rpc.server
```
