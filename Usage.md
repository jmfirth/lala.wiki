## Usage

### Listing Ignore Templates

To get a list of available ignore templates:

```sh
# Lists available ignore templates
lala list
```

### Using Ignore Templates

Lala can output both individual and combinations of ignore templates.  Lala outputs them as console messages which can be piped into another file for use.

Command line pattern:

```sh
lala <file>...
```

As a real-world example, let's build an ignore file for a [Git](https://git-scm.com) repository containing a [Visual Studio](https://www.visualstudio.com) solution with [ASP.NET](http://www.asp.net/)/C# projects that leverage [node](https://nodejs.org)/[npm](https://www.npmjs.com) tooling:

```sh
# Create a .gitignore file containing ignore patterns for Visual Studio and node projects
lala visualstudio node > .gitignore

# Another way
lala visualstudio >> .gitignore
lala node >> .gitignore

# Using Mercurial instead
lala visualstudio node > .hgignore
```