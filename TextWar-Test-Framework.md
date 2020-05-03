# TextWar Test Framework

In order to facilitate testing, we have written a test framework for TextWar. The TextWar framework is very small and simple, mainly providing

- Annotations
  - Client
  - Close
  - TextWarBefore
  - TextWarServerTest
  - TextWarAfter
- Runner
  - TextWarServerRunner

Just extend your test class, inherit TextWarServerRunner, and then define a main function, which directly calls doTest (YourTestClass.class).

TextWarBefore annotation is the tester that marks the first execution.

TextWarServerTest annotation is a tester executed in the middle of the mark.

TextWarAfter annotation is a tester that marks the last execution.

If you want to close a tester, just set the annotated doIt to false.

Client annotation In order to specify the Application object, we write ClientApplication.class

NativeListener annotation and Listener, EventManager use, here will be used as a listener, and you do not need to register, Runner will automatically register.

The Close annotation means that the server is closed immediately after the test.

In addition, you do not need to pass in a Server object for each tester. If it is passed in, it is the current server object.

```java
package cn.qqtextwar.tests;

import cn.qqtextwar.Server;
import cn.textwar.client.ClientApplication;
import cn.textwar.langs.PythonEvent;
import cn.textwar.plugins.EventManager;
import cn.textwar.plugins.Listener;
import cn.textwar.plugins.NativeListener;
import cn.textwar.plugins.events.CommandExecuteEvent;
import cn.textwar.utils.test.*;


@Client({ClientApplication.class})
@NativeListener
@Close
public class Test10 extends TextWarServerRunner implements Listener {

    public static void main(String[] args) {
        doTest(Test10.class);
    }

    @TextWarServerTest(doIt = false)
    public void test(Server server){
        server.getLogger().info("[RED]hhhh[DEFAULT]");
    }

    @TextWarServerTest
    public void test0(Server server){
        server.getLogger().info("[BLUE]hello[RED]world[BLUE]![DEFAULT]");

    }
    @EventManager
    public void pythonEvent(PythonEvent e){
        System.out.println(e);
    }

    @EventManager
    public void commandEvent(CommandExecuteEvent e){
        e.setCancelled(true);
        System.out.println(111);
    }
}

```