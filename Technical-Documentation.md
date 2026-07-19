## Add a new command
1. Navigate to [`Parser.py`](https://github.com/Aron22563/dotcop/blob/main/src/dotcop/core/cli/Parser.py).
2. Navigate to the `def sub_parser(self)` method block.
3. Add a new subparser block: 
```python
foo_parser = subparsers.add_parser("foo", help="foo command help", description="foo description")
```

## Add an argument to a command
1. Navigate to the command subparser block that you want to add an argument to. (see: [Add a new command](#add-a-new-command))
2. Create a argument group: 
```python
foo_argument_group = foo_parser.add_mutually_exclusive_group()
```
3. Add an argument to the argument group:
```python
foo_argument_group.add_argument("--argument_name", action="store_true", help="argument description")
```
_Further documentation on possible `add_argument` values: [argparse: `add_argument`](https://docs.python.org/3/library/argparse.html#argparse.ArgumentParser.add_argument)_