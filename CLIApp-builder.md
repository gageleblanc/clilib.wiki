If you want to fine-tune your command line options more, you'll need an entry point file that looks like this:

```
from clilib.builders.app import CLIApp

def main():
    test_app = CLIApp()
    # New CLIApp allows for aliases
    test_app.add_subcommand("hello", "path.to.module.cli")
    test_app.add_subcommand("world", "path.to.module.cli")
    test_app.add_subcommand("another", "path.to.another.module")
    test_app.start_app()

if __name__ == "__main__":
    main()

```
A clilib command needs to be the path to a module with a callable attribute 'main' i.e.:
```
path.to.module
|-- __init__.py
|-- cli.py
```