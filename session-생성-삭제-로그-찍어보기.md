`HttpSessionListener` 구현하여 session 생성정보를 볼수 있다.

```
package javax.servlet.http;

import java.util.EventListener;

public interface HttpSessionListener extends EventListener {

    public void sessionCreated(HttpSessionEvent se);
    
    public void sessionDestroyed(HttpSessionEvent se);
    
}
```

`web.xml` listener 에 등록하여 사용
```
<listener>
 <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```