<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/logo.png" alt="jfx2web" width="130"></p>

# jfx2web

**JavaFX's components and look for the browser, in Java. You port your screens; you do not run the desktop app unchanged.**

If you know JavaFX, you know most of this already: the same names, the same properties, the same bindings. The result is an ordinary web page. The visitor needs no plugin and no Java.

**Try it in your browser:** [JavaFX's demo app Ensemble](https://jfx2web.github.io/ensemble/) · [controls](https://jfx2web.github.io/demos/gallery.html) · [the same in dark](https://jfx2web.github.io/demos/gallery.html?base=3a3f44) · [charts](https://jfx2web.github.io/demos/charts.html) · [lists, tables, trees](https://jfx2web.github.io/demos/data.html) · [all demos](https://jfx2web.github.io)

<p align="center"><a href="https://jfx2web.github.io/ensemble/"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/ensemble.png" alt="Nine samples of JavaFX's demo app Ensemble, running in Chrome: a stopwatch, a puzzle, a picture shelf, three charts, a calculator, a digital clock and coloured circles" width="820"></a></p>

These are samples from Ensemble, the demo app of JavaFX itself. They run in Chrome here, each with its Java source beside it. We changed only their imports and the way they find their files.

```java
var name = new TextField();
var greeting = new Label();
var hello = new Button("Say hello");
hello.disableProperty().bind(name.textProperty().isEmpty());
hello.setOnAction(e -> greeting.setText("Hello, " + name.getText()));
Theme.modena();
Live.mount("app", new VBox(12, name, hello, greeting));
```

## What you can expect, and what not

**You can expect:**

- the controls you use every day: buttons, fields, lists, tables, trees, menus, dialogs and charts, and also shapes, effects and animations
- your properties, bindings and observable lists, unchanged
- JavaFX's look, in any base colour
- small pages, because a page carries only what it uses

**Please do not expect:**

- **your app to run unchanged.** You change the imports and write a new start, and some screens need more work than that.
- **all of JavaFX.** We do not aim for that. 3D, FXML, and Swing inside JavaFX are not there today.
- **a finished product.** This is version 0.1, from December 2026. There are snapshots on Maven Central, no release yet. The class names will move to JavaFX's own `javafx.*`. We have tested it only in Chrome.

It is a good fit if you have a JavaFX app and want some of its screens on the web, or if you want to write a small web app and JavaFX is what you know. If you need the same application on every platform from one code base, look at [WebFX](https://webfx.dev).

## The look

<p align="center">
<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/gallery-light.png" alt="Buttons, check boxes, text fields, a slider and a progress bar in Chrome, in JavaFX's modena look" width="49%">
<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/gallery-dark.png" alt="The same page drawn from a dark base colour" width="49%">
</p>

This is one page in Chrome, with two base colours: `Theme.modena()` and `Theme.modena("#3a3f44")`. Modena is JavaFX's own theme.

<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/ensemble-compare.png" alt="Three Ensemble samples: above in Chrome with jfx2web, below in JavaFX" width="820"></p>

Above: jfx2web in Chrome. Below: the same samples in JavaFX.

## How it works

- **The state of your app stays as it is.** Properties, bindings and observable lists are JavaFX's own classes. We use its module `javafx.base` unchanged.
- **Each control is HTML inside,** written in Java with [luvml](https://github.com/luvml/luvml). The browser does the layout and draws the text.
- **[TeaVM](https://teavm.org) compiles your Java to JavaScript,** and leaves out what a page does not use.

## Mix it with other ways to write a page

jfx2web fills one element of your page. The rest of the page can be anything:

- HTML that Java writes on the server, with [luvml](https://github.com/luvml/luvml)
- a Vue template written in Java, with [luvue](https://github.com/luvml/luvue)
- a view in Java that runs in the browser, with [luvtea](https://github.com/luvml/luvtea)
- JavaFX controls, with jfx2web

**[This page uses all four.](https://jfx2web.github.io/mixed/)** The luvtea part and the JavaFX slider on it follow the same JavaFX property. So you do not have to move a whole website. You can start with one table or one form.

## What we measured

All figures are from 24 December 2026.

- **Size:** a small hello page is 96 KB of compressed JavaScript. The page with the controls above is 128 KB. Both include the parts of `javafx.base` that they use.
- **Long lists:** a list with 100,000 rows opens in about 0.15 seconds. Only 18 row elements are in the page, and they are used again while you scroll.
- **The look:** we wrote modena's rules once in Java, and print them for the browser and for JavaFX. Real JavaFX draws its controls with our rules, and we compare the pictures with its own modena. 104 of 104 are identical in every pixel. In the browser the pictures are close and not identical, because it draws text and edges in its own way.
- **Behaviour:** 623 checks run in Chrome, with mouse and keyboard, and all pass.
- **Ensemble:** it has 136 samples. 129 of them compile with only their imports and file lookups changed, and all 129 run in Chrome without an error. 122 also look right. We judged that by eye, picture beside picture, and we have not used every sample in every way yet. The other seven looked different from JavaFX. 128 are on the demo site; we left one out because it shows a company's logo. The seven samples that do not compile are for 3D, FXML and Swing.

## Why it is small on purpose

**We learned this from [TeaVM](https://teavm.org).** TeaVM does not promise the complete Java class library. It supports the part that people need, and it does that well. Its compiler follows your program and leaves out everything that the program does not use.

So code that you do not use costs the visitor nothing. But it still costs the people who write it. Every class that a library promises has to be written, tested, and kept up to date with JavaFX, and it has to work together with all the others. This work grows much faster than the number of classes. For a small project it is a bigger problem than the size of the download.

That is why we do not aim for all of JavaFX. We take the parts that real screens need, one after the other, and we say what is missing.

## Thanks

- **[WebFX](https://github.com/webfx-project/webfx) and Bruno Salmon.** WebFX is the project that inspired this one. It showed that a JavaFX application can be a real web page, long before we started. Its goal is much larger than ours: the same application, from one code base, in the browser, on the desktop and on phones. It is still in progress. jfx2web is a shortcut: it gives up the unchanged application, and works within that limited scope.
- **[TeaVM](https://github.com/konsoletyper/teavm) and Alexey Andreev.** Without TeaVM there would be no jfx2web. It also set the example of how small a Java program in a browser can be.
- **[OpenJFX](https://openjfx.io).** The design of the components, `javafx.base`, the modena theme and Ensemble are all its work.

## Java in places where it has not been yet

"Write once, run anywhere" was Java's first promise. We like to read it in a simple way: **what you have learned in Java should be useful everywhere.** You should not have to start again in another language because your next program runs in a browser, or has to be a small native file.

- **Native code:** [j2llvm](https://github.com/j2native/j2llvm) compiles Java classes to small native libraries, and [j2asm](https://github.com/j2native/j2asm) lets you write assembly in Java.
- **Web pages:** [luvml](https://github.com/luvml/luvml) for HTML, [luvs](https://github.com/luvml/luvs) for CSS, and [luvtea](https://github.com/luvml/luvtea) for code in the browser.
- **JavaScript libraries:** [ts2jso](https://github.com/teavmfans/ts2jso) generates Java classes for them.
- **From the web to JavaFX, and back:** the [prosefx](https://github.com/prosefx/web) editor began as a JavaScript library. It became a JavaFX editor in Java, and now it runs in the browser again.
- **JavaFX's components in the browser:** that is jfx2web.

The longer story, with an example for every one of these, is on the page of [javafanboys](https://github.com/javafanboys).

## Repositories

- [jfx2web](https://github.com/jfx2web/jfx2web): the core. Nodes, layout, events and animation, [what you need to write a component of your own](https://github.com/jfx2web/jfx2web/blob/main/docs/write-a-component.md), and the engine that prints JavaFX CSS for the browser.
- [components](https://github.com/jfx2web/components): controls, tables, graphics, charts, media and the modena theme, with their checks. An app needs this one dependency.
- [demos](https://github.com/jfx2web/demos): small pages to copy from, and a component written outside the library.
- [ensemble](https://github.com/jfx2web/ensemble): builds the demo site's Ensemble from JavaFX's own samples, all in Java.
- [jfx2web.github.io](https://github.com/jfx2web/jfx2web.github.io): the demo pages.

Our code is under the Apache License 2.0. Three parts keep JavaFX's own licence, the GPL 2 with the Classpath exception: the CSS engine, the modena theme, and one file with a colour grid. You can link them into a program under any licence.

This is an independent project. It is not affiliated with Oracle, OpenJFX, WebFX or TeaVM. Java and JavaFX are trademarks of Oracle.
