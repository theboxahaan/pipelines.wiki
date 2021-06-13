# class `Plumber`

An instance of this class is responsible for actually creating the pipeline using `Processor` objects and the provided input graph.
It sets up a series of producer-consumer relationships using `asyncio.Queue`s between different `Processor` nodes as specified in the input graph.

## Attributes

### `__liasion_q_graph` : *list*
This attribute is set by the `Plumber._parse_input_graph` method and holds the liason queue graph for the specified `input_d`. *Liason Queues* are the `asyncio.Queue`s that build the ***producer-consumer*** relationships between the nodes of the graph. The structure is inspired by an adjacency graph -

As an example a dummy `input_d` and its resulting `liason_q_graph` is shown
```python
input_d = \
{
    'nodes': {
        'n1': {'coro': ..., 'args': {...} },
        'n2': {'coro': ...},
        'n3': {'coro': ...},
        'n4': {'coro': ..., 'properties': {'aggregate_inputs': False }},
    },
    'graph': {
        'n1': ('n2', ),
        'n2': ('n3', 'n4'),
        'n3': ('n4', ),
        'n4': None,
    },
   
}
```

```python
self.__liason_q_graph = \
[[None, <asyncio.Queue at 0xadd1>, None, None],
 [None, None, <asyncio.Queue at 0xadd2>, <asyncio.Queue at 0xadd3>],
 [None, None, None, <asyncio.Queue at 0xadd3>],
 [None, None, None, None]] 
``` 
Note, that when `aggregate_inputs` is set to `False`, the inputs to that node are treated mutually independent. For example, in the above graph the input queue of node `n4` would look like - 
```bash
# with aggregate_inputs: False         with aggregate_inputs: True

   ┌-------------┐                     ┌------------------------┐
   | (output n2) |                     | (output n2, output n3) |
   ┌-------------┐                     ┌------------------------┐
   | (output n3) |                     | (output n2, output n3) |
   ┌-------------┐                     └------------------------┘
   | (output n3) |                                           
   ┌-------------┐                                           
   | (output n2) |                                           
   └-------------┘                                           
```

### `__node_list` : *list*
A list of `Processor` instances correspoding to each node.

### `__coro_map` : *function*
Function that takes the `input_d['nodes']['coro']` as input and returns the appropriate coroutine as output.

### `__env_vars` : *dict*
A dictionary containing variables that the caller of `Plumber` might want to pass to the `Processor` instances. This `dict` is set as the `Processor._env_vars` attribute of every node in the graph.
 
### `__input_d` : *dict*
The input data structure containing the node descriptions and the connecting graph
```python
input_d = \
{
    nodes: {...},
    graph: {...},
}
```
