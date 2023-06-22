# 章节02 - 游戏循环

在本章中，我们将通过创建游戏循环来开始开发我们的游戏引擎。游戏循环是每个游戏的核心组成部分。它基本上是一个无限循环，负责定期处理用户输入、更新游戏状态和渲染到屏幕。

你可以在这里找到本章的完整源代码[here](https://github.com/lwjglgamedev/lwjglbook/chapter-02).

## 基础

以下片段显示了游戏循环的结构：

```java
while (keepOnRunning) {
    input();
    update();
    render();
}
```

该input方法负责处理用户输入（击键、鼠标移动等）。该update方法负责更新游戏状态（敌方位置、AI 等），最后是 theso，仅此而已吗？我们完成了游戏循环吗？嗯，还没有。上面的代码片段有很多陷阱。首先，游戏循环运行的速度会因运行它的机器而异。如果机器足够快，用户甚至无法看到游戏中正在发生的事情。此外，该游戏循环将消耗所有机器资源。

首先，我们可能想要分别控制游戏状态更新的周期和游戏渲染到屏幕的周期。我们为什么要做这个？嗯，以恒定的速率更新我们的游戏状态更为重要，尤其是如果我们使用一些物理引擎。相反，如果我们的渲染没有及时完成，那么在处理我们的游戏循环时渲染旧帧是没有意义的。我们可以灵活地跳过一些帧。

## 执行

在检查游戏循环之前，让我们创建将构成引擎核心的支持类。我们将首先创建一个封装游戏逻辑的接口。通过这样做，我们将使我们的游戏引擎在不同的章节中可重用。该接口将具有初始化游戏资产 ( init)、处理用户输入 ( input)、更新游戏状态 ( update) 和清理资源 ( cleanup) 的方法。

```java
package org.lwjglb.engine;

import org.lwjglb.engine.graph.Render;
import org.lwjglb.engine.scene.Scene;

public interface IAppLogic {

    void cleanup();

    void init(Window window, Scene scene, Render render);

    void input(Window window, Scene scene, long diffTimeMillis);

    void update(Window window, Scene scene, long diffTimeMillis);
}
```

正如你所看到的，有一些类实例我们还没有定义（Window和Scene）Render和一个名为的参数diffTimeMillis，它保存在这些方法的调用之间传递的毫秒数。

让我们从Window课堂开始。我们将在这个类中封装所有对 GLFW 库的调用来创建和管理一个窗口，它的结构是这样的：

```java
package org.lwjglb.engine;

import org.lwjgl.glfw.GLFWVidMode;
import org.lwjgl.system.MemoryUtil;
import org.tinylog.Logger;

import java.util.concurrent.Callable;

import static org.lwjgl.glfw.Callbacks.glfwFreeCallbacks;
import static org.lwjgl.glfw.GLFW.*;
import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.system.MemoryUtil.NULL;

public class Window {

    private final long windowHandle;
    private int height;
    private Callable<Void> resizeFunc;
    private int width;
    ...
    ...
    public static class WindowOptions {
        public boolean compatibleProfile;
        public int fps;
        public int height;
        public int ups = Engine.TARGET_UPS;
        public int width;
    }
}
```

如您所见，它定义了一些属性来存储窗口句柄、宽度和高度以及一个回调函数，该函数将在窗口调整大小时调用。它还定义了一个内部类来设置一些选项来控制窗口创建：

* `compatibleProfile`: 这控制我们是否要使用以前版本中的旧函数（不推荐使用的函数）。
* `fps`: 定义每秒目标帧数 (FPS)。如果它的值等于 os 小于零，则意味着我们不想设置目标，而是使用监视器刷新作为目标 FPS。为了做到这一点，我们将使用 v-sync（即glfwSwapBuffers在交换缓冲区并返回之前从调用时间开始等待的屏幕更新次数）。
* `height`: 所需的窗口高度。
* `width`: 所需的窗口宽度.
* `ups`: 定义每秒的目标更新次数（初始化为默认值）。

让我们检查 `Window` 类的构造函数：

```java
public class Window {
    ...
    public Window(String title, WindowOptions opts, Callable<Void> resizeFunc) {
        this.resizeFunc = resizeFunc;
        if (!glfwInit()) {
            throw new IllegalStateException("Unable to initialize GLFW");
        }

        glfwDefaultWindowHints();
        glfwWindowHint(GLFW_VISIBLE, GL_FALSE);
        glfwWindowHint(GLFW_RESIZABLE, GL_TRUE);

        glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
        glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 2);
        if (opts.compatibleProfile) {
            glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_COMPAT_PROFILE);
        } else {
            glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
            glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
        }

        if (opts.width > 0 && opts.height > 0) {
            this.width = opts.width;
            this.height = opts.height;
        } else {
            glfwWindowHint(GLFW_MAXIMIZED, GLFW_TRUE);
            GLFWVidMode vidMode = glfwGetVideoMode(glfwGetPrimaryMonitor());
            width = vidMode.width();
            height = vidMode.height();
        }

        windowHandle = glfwCreateWindow(width, height, title, NULL, NULL);
        if (windowHandle == NULL) {
            throw new RuntimeException("Failed to create the GLFW window");
        }

        glfwSetFramebufferSizeCallback(windowHandle, (window, w, h) -> resized(w, h));

        glfwSetErrorCallback((int errorCode, long msgPtr) ->
                Logger.error("Error code [{}], msg [{]]", errorCode, MemoryUtil.memUTF8(msgPtr))
        );

        glfwSetKeyCallback(windowHandle, (window, key, scancode, action, mods) -> {
            if (key == GLFW_KEY_ESCAPE && action == GLFW_RELEASE) {
                glfwSetWindowShouldClose(window, true); // We will detect this in the rendering loop
            }
        });

        glfwMakeContextCurrent(windowHandle);

        if (opts.fps > 0) {
            glfwSwapInterval(0);
        } else {
            glfwSwapInterval(1);
        }

        glfwShowWindow(windowHandle);

        int[] arrWidth = new int[1];
        int[] arrHeight = new int[1];
        glfwGetFramebufferSize(windowHandle, arrWidth, arrHeight);
        width = arrWidth[0];
        height = arrHeight[0];
    }
    ...
}
```

我们首先设置一些窗口提示来隐藏窗口并将其设置为可调整大小。之后，我们设置 OpenGL 版本并根据窗口选项设置核心或兼容配置文件。然后，如果我们没有设置首选的宽度和高度，我们将获得主要的显示器尺寸来设置窗口大小。然后我们通过调用来创建窗口，glfwCreateWindow并在调整窗口大小或检测窗口终止（ESC按下键时）时设置一些回调。如果我们想手动设置目标 FPS，我们调用glfwSwapInterval(0)以禁用垂直同步，最后，我们显示窗口并获取帧缓冲区大小（用于 render() 的窗口部分）。

该类的其余方法Window用于清理资源、调整大小回调、一些获取窗口大小的方法以及轮询事件和检查窗口是否应该关闭的方法。

```java
public class Window {
    ...
    public void cleanup() {
        glfwFreeCallbacks(windowHandle);
        glfwDestroyWindow(windowHandle);
        glfwTerminate();
    }

    public int getHeight() {
        return height;
    }

    public int getWidth() {
        return width;
    }

    public boolean isKeyPressed(int keyCode) {
        return glfwGetKey(windowHandle, keyCode) == GLFW_PRESS;
    }

    public void pollEvents() {
        glfwPollEvents();
    }

    protected void resized(int width, int height) {
        this.width = width;
        this.height = height;
        try {
            resizeFunc.call();
        } catch (Exception excp) {
            Logger.error("Error calling resize callback", excp);
        }
    }

    public void update() {
        glfwSwapBuffers(windowHandle);
    }

    public boolean windowShouldClose() {
        return glfwWindowShouldClose(windowHandle);
    }
    ...
}
```

该类Scene将包含 3D 场景未来元素（模型等）。现在它只是一个空的占位符：

```java
package org.lwjglb.engine.scene;

public class Scene {

    public Scene() {
    }

    public void cleanup() {
        // Nothing to be done here yet
    }
}
```

该类Render现在只是另一个占位符，它只是清除屏幕：

```java
package org.lwjglb.engine.graph;

import org.lwjgl.opengl.GL;
import org.lwjglb.engine.Window;
import org.lwjglb.engine.scene.Scene;

import static org.lwjgl.opengl.GL11.*;

public class Render {

    public Render() {
        GL.createCapabilities();
    }

    public void cleanup() {
        // Nothing to be done here yet
    }

    public void render(Window window, Scene scene) {
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    }
}
```

现在我们可以在一个名为的新类中实现游戏循环，Engine它的开头如下所示：

```java
package org.lwjglb.engine;

import org.lwjglb.engine.graph.Render;
import org.lwjglb.engine.scene.Scene;

public class Engine {

    public static final int TARGET_UPS = 30;
    private final IAppLogic appLogic;
    private final Window window;
    private Render render;
    private boolean running;
    private Scene scene;
    private int targetFps;
    private int targetUps;

    public Engine(String windowTitle, Window.WindowOptions opts, IAppLogic appLogic) {
        window = new Window(windowTitle, opts, () -> {
            resize();
            return null;
        });
        targetFps = opts.fps;
        targetUps = opts.ups;
        this.appLogic = appLogic;
        render = new Render();
        scene = new Scene();
        appLogic.init(window, scene, render);
        running = true;
    }

    private void cleanup() {
        appLogic.cleanup();
        render.cleanup();
        scene.cleanup();
        window.cleanup();
    }

    private void resize() {
        // Nothing to be done yet
    }
    ...
}
```

该类Engine在构造函数中接收窗口的标题、窗口选项和对IAppLogic接口实现的引用。在构造函数中，它创建Window,Render和Scene类的实例。该cleanup方法只是调用其他类cleanup资源。游戏循环在定义run如下的方法中定义：

```java
public class Engine {
    ...
    private void run() {
        long initialTime = System.currentTimeMillis();
        float timeU = 1000.0f / targetUps;
        float timeR = targetFps > 0 ? 1000.0f / targetFps : 0;
        float deltaUpdate = 0;
        float deltaFps = 0;

        long updateTime = initialTime;
        while (running && !window.windowShouldClose()) {
            window.pollEvents();

            long now = System.currentTimeMillis();
            deltaUpdate += (now - initialTime) / timeU;
            deltaFps += (now - initialTime) / timeR;

            if (targetFps <= 0 || deltaFps >= 1) {
                appLogic.input(window, scene, now - initialTime);
            }

            if (deltaUpdate >= 1) {
                long diffTimeMillis = now - updateTime;
                appLogic.update(window, scene, diffTimeMillis);
                updateTime = now;
                deltaUpdate--;
            }

            if (targetFps <= 0 || deltaFps >= 1) {
                render.render(window, scene);
                deltaFps--;
                window.update();
            }
            initialTime = now;
        }

        cleanup();
    }
    ...
}
```

循环从计算两个参数开始：它们控制更新 timeU和渲染调用timeR之间的最大经过时间（以毫秒为单位）。如果这些时间段被消耗，我们需要更新游戏状态或渲染。在后一种情况下，如果目标 FPS 设置为 0，我们将依赖垂直同步刷新率，因此我们只需将值设置为0. 循环通过轮询窗口上的事件开始，之后，我们以毫秒为单位获得当前时间。之后，我们得到更新和渲染调用之间经过的时间。如果我们已经超过了渲染（或垂直同步中的中继）的最大运行时间，我们通过调用来处理用户输入。如果我们超过了最大更新经过时间，我们通过调用更新游戏状态timeUtimeR0appLogic.inputappLogic.update. 我们已经过了渲染（或垂直同步中的中继）的最大经过时间，我们通过调用来触发渲染调用render.render。

在循环结束时，我们调用cleanup释放资源的方法。

最后Engine完成如下：
```java
public class Engine {
    ...
    public void start() {
        running = true;
        run();
    }

    public void stop() {
        running = false;
    }
}
```

关于线程的一点说明。GLFW 需要从主线程初始化。事件的轮询也应该在该线程中完成。因此，我们不会为游戏循环创建一个单独的线程，这在游戏中很常见，我们将从主线程执行所有内容。这就是我们没有Thread在start方法中创建新的原因。

最后，我们只是将Main类简化为：
```java
package org.lwjglb.game;

import org.lwjglb.engine.*;
import org.lwjglb.engine.graph.Render;
import org.lwjglb.engine.scene.Scene;

public class Main implements IAppLogic {

    public static void main(String[] args) {
        Main main = new Main();
        Engine gameEng = new Engine("chapter-02", new Window.WindowOptions(), main);
        gameEng.start();
    }

    @Override
    public void cleanup() {
        // Nothing to be done yet
    }

    @Override
    public void init(Window window, Scene scene, Render render) {
        // Nothing to be done yet
    }

    @Override
    public void input(Window window, Scene scene, long diffTimeMillis) {
        // Nothing to be done yet
    }

    @Override
    public void update(Window window, Scene scene, long diffTimeMillis) {
        // Nothing to be done yet
    }
}
```

我们只是创建实例并在方法Engine中启动它。main该类Main还实现了IAppLogic现在只是空的接口。

[Next chapter](../chapter-03/chapter-03.md)