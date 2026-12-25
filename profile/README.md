<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/logo.png" alt="jfx2web" width="130"></p>

# jfx2web

**JavaFX in the browser, as plain HTML, CSS and JavaScript.**

jfx2web gives JavaFX's components and look to web pages. You write Java with JavaFX's own names, properties and bindings. [TeaVM](https://teavm.org) compiles it to JavaScript. The visitor needs no Java and no plugin, and nothing runs on a server.

**Try it:** [JavaFX's demo app Ensemble](https://jfx2web.github.io/ensemble/) · [a hello world with its source](https://jfx2web.github.io/demos/hello-button.html) · [controls](https://jfx2web.github.io/demos/gallery.html) · [charts](https://jfx2web.github.io/demos/charts.html) · [lists, tables, trees](https://jfx2web.github.io/demos/data.html) · [all demos](https://jfx2web.github.io)

<p align="center"><a href="https://jfx2web.github.io/ensemble/"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/ensemble-page.png" alt="The candle stick chart sample of Ensemble in Chrome, with the menu of all samples" width="820"></a></p>

## In short

- **Is it GWT, WebAssembly, CheerpJ or WebFX?** No. There is no JVM in the page, and the controls are not painted on a canvas. It is TeaVM, and [luvml](https://github.com/luvml/luvml), a small Java library that writes HTML.
- **What is in the page?** Real HTML. A button is an HTML button and a label is text. You can select it, find it with Ctrl+F, and search engines that run JavaScript can read it.
- **Can it be mixed with other code?** Yes. jfx2web fills one element of a page. The rest can be normal HTML, Vue or anything else. [This page](https://jfx2web.github.io/mixed/) has HTML from the server, a Vue template, a reactive view and JavaFX controls, all written in Java.
- **Do the sources of an app change?** No. An app keeps its `javafx.*` imports. In Maven it takes jfx2web instead of OpenJFX.
- **Is it all of JavaFX?** No, and that is not the goal. It covers the look and the API of the part that apps use. What is missing is marked: the compiler names the line, and the call says so.
- **Is it finished?** No. It is version 0.1, with snapshots on Maven Central and no release yet. It is tested only in Chrome. There is no 3D and no FXML.

## Small and fast

- **[Hello world with a button](https://jfx2web.github.io/demos/hello-button.html):** 206 KB, or **78 KB compressed**. It is ready 0.64 seconds after the page is opened. The program itself starts in 140 ms.
- **A typical Ensemble sample:** 296 KB, or about 107 KB compressed. It is ready after 0.6 to 1.1 seconds, of which 110 to 500 ms is the start.
- **Long lists:** a list with 100,000 rows opens in about 0.15 seconds. Only 18 row elements are in the page.

JavaFX's properties, bindings and the modena look are included in these sizes. The times are first visits to the live site from a laptop, with nothing in the cache.

Two things keep it small. The browser does the layout and draws the text, so the page does not bring an engine for that. And TeaVM leaves out everything that a page does not use.

## Ensemble

Ensemble is JavaFX's own demo app, with 136 samples. **128 of them run** on the demo site, each on its own page with its source. The sources are JavaFX's own, with no line changed. Not there: five 3D samples, Swing, FXML, and one that shows a company's logo. A sample that does not fully work says so on its page.

<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/ensemble-samples.png" alt="Six Ensemble samples in Chrome: tree table, picture shelf, puzzle, digital clock, gauge and pie chart" width="820"></p>

The next picture shows three samples twice: above in Chrome, below in JavaFX.

<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/ensemble-compare.png" alt="Three Ensemble samples: above in Chrome, below in JavaFX" width="820"></p>

## The look

JavaFX's theme modena is written once in Java and printed twice: as CSS for the browser and as JavaFX CSS. Real JavaFX draws its controls with these rules, and the pictures are compared with its own modena: 104 of 104 are identical in every pixel. In the browser they are close and not identical, because it draws text and edges in its own way. Modena works from any base colour.

<p align="center">
<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/gallery-light.png" alt="Controls in Chrome, in JavaFX's modena look" width="49%">
<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/gallery-dark.png" alt="The same page drawn from a dark base colour" width="49%">
</p>

**Other themes, as an experiment:** [AtlantaFX](https://github.com/mkpaz/atlantafx) 3.0.0 is JavaFX CSS, and jfx2web can convert that. An app sets the theme as on the desktop, with `Application.setUserAgentStylesheet`; the build finds the stylesheet and converts it. 93 % of a theme's declarations are translated today. Some sizes still differ by a few pixels, and AtlantaFX's own extra controls are not there yet. [See it here.](https://jfx2web.github.io/atlantafx/)

<p align="center"><img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/atlantafx.png" alt="The same controls in three AtlantaFX themes: Primer Light, Primer Dark and Dracula" width="820"></p>

## How it is made

Three small Java libraries carry it. **[luvml](https://github.com/luvml/luvml)** writes HTML:

<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/made-luvml.png" alt="A Java method that returns a list, and the HTML that comes out" width="820">

**[luvs](https://github.com/luvml/luvs)** writes CSS:

<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/made-luvs.png" alt="A Java enum with CSS rules, and the CSS that comes out" width="820">

**[luvtea](https://github.com/luvml/luvtea)** runs both in the browser. It can also be used alone, for an interface in HTML with its logic in Java:

<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/made-luvtea.png" alt="A counter in plain Java, and what it shows after three clicks" width="820">

A JavaFX control is then a small class: its HTML, its look, and JavaFX's own properties between them. The properties, bindings and observable lists are JavaFX's module `javafx.base`, unchanged.

<img src="https://raw.githubusercontent.com/jfx2web/.github/main/profile/made-control.png" alt="The source of the control Hyperlink and a part of its style" width="820">

Your own components are written in the same way: [how to write one](https://github.com/jfx2web/jfx2web/blob/main/docs/write-a-component.md).

The library has 644 checks that run in Chrome, with mouse and keyboard.

## Why it is small on purpose

TeaVM does not promise the complete Java class library. It supports the part that people need, and does that well. jfx2web follows that example. Code that a page does not use costs the visitor nothing, but every class that a library promises has to be written, tested and kept up to date. That work grows much faster than the number of classes.

If you need the same application on every platform from one code base, look at [WebFX](https://webfx.dev).

## Repositories

- [jfx2web](https://github.com/jfx2web/jfx2web): the core. Nodes, layout, events and animation, what a component is written with, and the engine that prints JavaFX CSS for the browser.
- [components](https://github.com/jfx2web/components): controls, tables, graphics, charts, media and the modena theme, with their checks. An app needs this one dependency.
- [demos](https://github.com/jfx2web/demos): small pages to copy from, and a component written outside the library.
- [ensemble](https://github.com/jfx2web/ensemble): builds the demo site's Ensemble from JavaFX's own samples, all in Java.
- [jfx2web.github.io](https://github.com/jfx2web/jfx2web.github.io): the demo site.

## Thanks

- **[WebFX](https://github.com/webfx-project/webfx) and Bruno Salmon.** WebFX inspired this project. It showed that a JavaFX application can be a real web page, and its goal is much larger.
- **[TeaVM](https://github.com/konsoletyper/teavm) and Alexey Andreev.** Without TeaVM there would be no jfx2web.
- **[OpenJFX](https://openjfx.io).** The design of the components, `javafx.base`, modena and Ensemble are its work.

jfx2web is developed with the help of AI (Claude Code). The code is under the Apache License 2.0. Some parts keep JavaFX's own licence, the GPL 2 with the Classpath exception: the CSS engine, the modena theme, one file with a colour grid, and the generated declarations of what is missing. They can be linked into a program under any licence.

It is one part of a larger idea: Java in places where it has not been yet. The other parts are on the page of [javafanboys](https://github.com/javafanboys).

This is an independent project. It is not affiliated with Oracle, OpenJFX, WebFX, TeaVM or AtlantaFX. Java and JavaFX are trademarks of Oracle.
