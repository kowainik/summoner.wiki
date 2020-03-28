Configuration file to use for demo purposes:

```toml
owner      = "demo"
fullName   = "Summoner Demo"
email      = "demo@demo.com"
```

Plan for demo session:

```shell
# Let's scaffold a demo project from the scratch
summon new demo-project --no-upload with --benchmark without --test
... interactive process ...
  Name: demo-project
  Cabal: <Enter>
  Stack: <Enter>
  Description: Demo project
  Category: Testing, Demo
  GitHub actions: yes
  GitHub: yes
  Travis: yes
  AppVeyor: Y
  Lib: yes
  Exe: Y
  Tests: <Enter>
  Bench: y
  Custom prelude: <Enter> (relude, Relude)
  GHC versions: 8.6.5 8.6.6 8.6.7 -- to show error message
  GHC versions: 8.6.5
# Let's examine content of some generated files
cd demo-project
bat CHANGELOG.md
bat README.md
# Cool badges in README!
bat stack.yaml
bat stack-8.6.6.yaml
less demo-project.cabal
bat src/DemoProject.hs
bat benchmark/Main.hs
# Let's build project!
cabal build --enable-tests --enable-benchmarks
cabal bench
# Thanks for watching the full demo!
```
## TUI Demo

```shell
# Let's scaffold a demo project from the scratch
summon new project-name with --benchmark without --test
... TUI Interface ...
  Name: demo-project
  Cabal:
  Stack:
  Description: Demo project
  Category: Testing, Demo
  GitHub actions: yes
  GitHub: yes
  Travis: yes
  AppVeyor: Y
  Lib: yes
  Exe: Y
  Tests: <Enter>
  Bench: y
  Custom prelude: <Enter> (relude, Relude)
  GHC versions: 8.6.5 8.6.6 8.6.7 -- to show error message
  GHC versions: 8.6.5
# Let's examine content of some generated files
cd demo-project
bat README.md
bat stack.yaml
bat demo-project.cabal
bat src/DemoProject.hs
bat benchmark/Main.hs
# Let's build the project!
cabal build --enable-tests --enable-benchmarks
cabal bench
```

# Commands for recording and uploading demo:

```shell
asciinema rec -t "Summoner 2.0 CLI demo" -i 1 demo-summoner-cli.cast  # start recording
asciinema upload demo-summoner-cli.cast # upload demo
```