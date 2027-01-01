The same folders every time you start a project? Pick a template, give it a name, and the structure is created wherever you want.

![Demo of the app](demo.gif)

## What it does

- **New project:** you see the structure before creating it, and it never overwrites a folder that already exists.
- **Template Creator:** build your own templates.
- **Find similar:** groups the projects you already have with the same structure and suggests a template.

![Creating a template](criar.png)

## Tools

Each tool has its own interface and creates one kind of ready-made project. You can also make your own from a [template](https://github.com/goncalo-floro/easytp-tool-template).

## In Claude

Say what you want to make, and Claude picks the tool and writes its file. [Install the plugin](https://claude.ai/customize/plugins/id/3f172d71-ce53-4c08-87a3-f5f084d9b496%40anthropic-plugin-directory?via=directory) and ask for it in a chat.

## In the terminal too

The `easytp` command does everything the app does, without opening anything. It needs Python.

```
easytp new website "My site"
easytp list
easytp update
easytp help
```

`easytp new` on its own asks everything step by step, and `easytp help` explains each command with examples. Installation instructions are on [GitHub](https://github.com/goncalo-floro/easy_templates#no-terminal).

## Where it runs

In the browser, in the terminal, as a Windows app, or with Python on Windows, macOS and Linux. It shows up in your language: English, Portuguese, Spanish, French or German. The terminal command speaks English and Portuguese.

**Check for updates**, at the bottom of the app, takes care of the app and the tools.
