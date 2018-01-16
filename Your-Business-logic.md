You need to build 
:x:

| **Interface** | **In** | **Out** | **Async?** | **Write to Db** |
| --- | :---: | :---: | :---: | :---: |
| IGenericAction&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :x: | :x: |
| IGenericActionAsync&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: |
| IGenericActionWriteDb&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: |
| IGenericActionAsyncWriteDb&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|   |   |   |   |   |
| IGenericActionInOnly&lt;TIn&gt; | :white_check_mark: | :x: | :x: | :x: |
| IGenericActionInOnlyAsync&lt;TIn&gt; | :white_check_mark: | :x: | :white_check_mark: | :x: |
| IGenericActionInOnlyWriteDb&lt;TIn&gt; | :white_check_mark: | :x: | :x: | :white_check_mark: |
| IGenericActionInOnlyAsyncWriteDB&lt;TIn&gt; | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: |
|   |   |   |   |   |
| IGenericActionOutOnly&lt;TOut&gt; | :x: | :white_check_mark: | :x: | :x: |
| IGenericActionOutOnlyAsync&lt;TOut&gt; | :x: | :white_check_mark: | :white_check_mark: | :x: |
| IGenericActionOutOnlyWriteDb&lt;TOut&gt; | :x: | :white_check_mark: | :x: | :white_check_mark: |
| IGenericActionOutOnlyAsyncWriteDb&lt;TOut&gt; | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |



