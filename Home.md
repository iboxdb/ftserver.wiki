### How to disable Netbeans HTTP Monitor

Tools->Servers->Uncheck "Enable HTTP Monitor" for asynchronized servlet.

```
@WebServlet(name = "SServlet", urlPatterns = {"/s"}, asyncSupported = true)
public class SServlet extends HttpServlet {
}
```

