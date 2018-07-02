# Project Structure

A project developed by `MinApp` usually uses the below structure. You can check [the Demo](https://github.com/datvm/MinApp/tree/master/Demo) for the full project.

## Main/Backend project

This is the main processing project. It is actually a web server that will be called by the UI layer. During the development, the UI is web browser. In production, the UI is a WebBrowser control. If you are familiar with ASP.NET MVC, you should feel yourself at home.

The front-end UI files (HTML, CSS3 and Javascript) is also hosted by this project.

## Server-only project

This is a simple (usually) Windows Console app that host the backend for use during development. You will use a static port of your choice, and use your favorite Web Browser to access it.

## WPF project

This is your final production project. It is a WPF (or WinForm if you want) project that references to the Backend project, and has a `WebBrowser` control completely fill in the window.