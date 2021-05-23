# class `Processor`
**`master` : [de0c926](https://github.com/theboxahaan/pipelines/blob/de0c92666bfd47b6f329e9c7562f7880843c67a6/pipelines/processor.py)**

This class represents the nodes of the pipeline. Each `Processor` instance is tasked with performing an operation.
An operation can be anything like -
1. Reading input data from a source. *(see `InputProcessor`)*
2. Processing i.e. applying a coroutine to an input element.
3. Providing outputs for the pipeline.

```bash
                           ┌-----------------------[Processor]---------------------------┐     
 ┌-----------┐       ┌-----└---┐                                                    ┌----┘----┐
 | input_src |  -->  |         |      ┌-------------┐         ┌--------------┐      |         |
 └-----------┘       |  input  | ---> | input_queue |         | output_queue | ---> | output  |
                     | handler |      └-------------┘         └--------------┘      | handler |
 ┌-----------┐       |         |        |     ┌----------------┐    ^               |         |
 | input_src |  -->  |         |        └---> | processor_coro | ---┘               |         |
 └-----------┘       └----┐----┘              └----------------┘    ┌-------------┐ └----┐----┘
                          |                                         | accumulator |      |     
                          └-----------------------------------------└-------------┘------┘     

```

## Attributes
### `_name` : *str*
Contains the name *string* for that particular node

### `_uuid` : *str*
A unique identifier for that node.

### `_input_queue` : *asyncio.Queue*
The input Queue for the node. This queue contains `tuples` of the form `(input1, input2, ...)` with each `input` coming from the output of one of the input sources.

### `_output_queue` : *asyncio.Queue*
The output Queue for the node. This queue contains the output of the `_processor_coro` coroutine.

### `_processor_coro` : *coroutine object*
The associated coroutine with this `Processor` instance. This is the coroutine that does the actual processing expected of that node.
The function signature of this coroutine is - 

```python 
async def coro(self:Processor, q_elt:tuple, *args, **kwargs):
    ...
    return *something*
```
`self` is the `Processor` instance `coro` is running on and `q_elt` is the `tuple` popped off the `_input_queue`. `coro` can also be defined as a `@classmethod` to group related coroutines together as in the [demo](https://github.com/theboxahaan/pipelines/blob/de0c92666bfd47b6f329e9c7562f7880843c67a6/demos/server.py#L13)

In which case, the signature becomes - 
```python
@classmethod
async def coro(cls, self:Processor, q_elt:tuple, *args, **kwargs)
```
> The signature is also different for instances of class `InputProcessor` where `q_elt:tuple` ~> `q_out:asyncio.Queue` which is a reference to `_output_queue`. 

### `_output_accumulator` : *list*
An empty list to be used for persisting values across calls ? No specific use defined

### `_input_srcs` : *set*
A `set` of `asyncio.Queue`s represeting the input sources for that particular node. These queues are set up by the `Plumber` that is instrumenting the pipeline and are used for passing data between processors.

`_input_srcs` is used by the `_input_handler` to populate the `_input_queue` of the instance.

### `_output_dests` : *set*
Similar to `_input_srcs`, this is a `set` of `asyncio.Queue`s representing the output destinations for that particular node.
The `_output_handler` is responsible for populating theses queues with copies of the output of `_process`

### `_env_vars` : *dict*
This is a `dict` passed by the `Plumber` instrumenting the pipeline to each `Processor` node, containing "environment variables" i.e. variables from contexts that are not directly visible to the `Processor` member functions/variables.