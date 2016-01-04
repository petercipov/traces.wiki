Traces has support for tracing in your junit tests. Traces are enabled bz using TracesRule and junit @Rule annotation to initialize and log traces. 

```java
import com.petercipov.traces.junit.TraceRule;
import com.petercipov.traces.api.Trace;

public class VizuTraceRuleTest {
   
   @Rule
   public TraceRule traces = new TraceRule();

   @Test
   public void test() {
      final Traces trace = traces.trace();
      methodThatRequresTrace(trace);
   }
   ...
```