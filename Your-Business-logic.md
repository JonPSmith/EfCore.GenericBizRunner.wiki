You need to build 


## The GenericAction interfaces

| **Interface** | **In** | **Out** | **Async?** | **Write to Db** |
| --- | --- | --- | --- | --- |
| IGenericAction&lt;TIn, TOut&gt; | :ok: | :ok: | :no_entry_sign: | :no_entry_sign: |
| IGenericActionAsync&lt;TIn, TOut&gt; | :ok: | :ok: | :ok: | :no_entry_sign: |
| IGenericActionWriteDb&lt;TIn, TOut&gt; | :ok: | :ok: | :no_entry_sign: | :ok: |
| IGenericActionAsyncWriteDb&lt;TIn, TOut&gt; | :ok: | :ok: | :ok: | :ok: |
|   |   |   |   |   |
| IGenericActionInOnly&lt;TIn&gt; | :ok: | :no_entry_sign: | :no_entry_sign: | :no_entry_sign: |
| IGenericActionInOnlyAsync&lt;TIn&gt; | :ok: | :no_entry_sign: | :ok: | :no_entry_sign: |
| IGenericActionInOnlyWriteDb&lt;TIn&gt; | :ok: | :no_entry_sign: | :no_entry_sign: | :ok: |
| IGenericActionInOnlyAsyncWriteDB&lt;TIn&gt; | :ok: | :no_entry_sign: | :ok: | :ok: |
|   |   |   |   |   |
| IGenericActionOutOnly&lt;TOut&gt; | :no_entry_sign: | :ok: | :no_entry_sign: | :no_entry_sign: |
| IGenericActionOutOnlyAsync&lt;TOut&gt; | :no_entry_sign: | :ok: | :ok: | :no_entry_sign: |
| IGenericActionOutOnlyWriteDb&lt;TOut&gt; | :no_entry_sign: | :ok: | :no_entry_sign: | :ok: |
| IGenericActionOutOnlyAsyncWriteDb&lt;TOut&gt; | :no_entry_sign: | :ok: | :ok: | :ok: |



