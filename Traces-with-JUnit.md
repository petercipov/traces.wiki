Traces has support for tracing in your JUnit tests. Traces are enabled by using TracesRule and JUnit @Rule annotation to initialize and log traces. 

```java
import com.petercipov.traces.junit.TraceRule;
import com.petercipov.traces.api.Trace;

public class SomeTest {
   
   @Rule
   public TraceRule traces = new TraceRule();

   @Test
   public void test() {
      final Traces trace = traces.trace();
      methodThatRequresTrace(trace);
   }
   ...
```