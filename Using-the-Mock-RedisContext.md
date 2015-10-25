The RedisContext also includes a mock version of itself for testing. This allows tests to be run without having Redis running. The mock context writes all calls to an underlying SortedDictionary to emulate the RedisContext functionality.

To create a mock RedisContext you call RedisContextMock\<T\>.Create

```c#
var mockContext = RedisContextMock<ExampleContext>.Create();
```
