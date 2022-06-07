1. Create `CommonFactory`, get some routers and gRPC server:
```python
factory = CommonFactory()

grpc_router = factory.grpc_router
message_batch_router = factory.message_parsed_batch_router
event_batch_router = factory.event_batch_router

grpc_server = grpc_router.server
```

2. Create `Act` class instance with routers:
```python
act = Act(grpc_router, message_batch_router, event_batch_router)
```
Default relative path to Act handlers is `'/handlers'`. If you store your handlers in another directory, pass the path as an argument to `Act`:
```python
act = Act(grpc_router, message_batch_router, event_batch_router, handlers_package_relative_path='/my_handlers')
```

3. Create and start `GRPCServer`:
```python
GRPCServer = GRPCServer(grpc_server, act.handlers)
GRPCServer.start()
```

