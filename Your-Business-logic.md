You need to build 
:x:

## The GenericAction interfaces
| **Interface** | **In** | **Out** | **Async?** | **Write to Db** |
| --- | --- | --- | --- | --- |
| IGenericAction&lt;TIn, TOut&gt; | :ok: | :ok: | :x: | :x: |
| IGenericActionAsync&lt;TIn, TOut&gt; | :ok: | :ok: | :ok: | :x: |
| IGenericActionWriteDb&lt;TIn, TOut&gt; | :ok: | :ok: | :x: | :ok: |
| IGenericActionAsyncWriteDb&lt;TIn, TOut&gt; | :ok: | :ok: | :ok: | :ok: |
|   |   |   |   |   |
| IGenericActionInOnly&lt;TIn&gt; | :ok: | :x: | :x: | :x: |
| IGenericActionInOnlyAsync&lt;TIn&gt; | :ok: | :x: | :ok: | :x: |
| IGenericActionInOnlyWriteDb&lt;TIn&gt; | :ok: | :x: | :x: | :ok: |
| IGenericActionInOnlyAsyncWriteDB&lt;TIn&gt; | :ok: | :x: | :ok: | :ok: |
|   |   |   |   |   |
| IGenericActionOutOnly&lt;TOut&gt; | :x: | :ok: | :x: | :x: |
| IGenericActionOutOnlyAsync&lt;TOut&gt; | :x: | :ok: | :ok: | :x: |
| IGenericActionOutOnlyWriteDb&lt;TOut&gt; | :x: | :ok: | :x: | :ok: |
| IGenericActionOutOnlyAsyncWriteDb&lt;TOut&gt; | :x: | :ok: | :ok: | :ok: |



