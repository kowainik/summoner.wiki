Configuration file to use for demo purposes:

```toml
owner      = "ChShersh"
fullName   = "Dmitrii Kovanikov"
email      = "demo@demo.com"

test = true
extensions = [ "OverloadedStrings", "TypeApplications" ]
stylish.url = "https://raw.githubusercontent.com/kowainik/org/master/.stylish-haskell.yaml"
```

Plan for demo session:

```shell
# Make sure you're using the latest version (git hash might be different though)
$ summon --version
# You can check the list of all available commands with the --help option
$ summon --help | less
...
# You can specify some options through TOML configuration
$ cat .summoner-demo.toml
...
# Usually you put your default configs under ~/.summoner.toml, but let's use demo config
$ summon new demo --file .summoner-demo.toml with --benchmark without --test
... interactive process ...
  Name: demo-project
  Cabal: <Enter>
  Stack: <Enter>
  Description: Demo project
  Category: Testing, Demo
  GitHub: yes
  Travis: yes
  AppVeyor: Y
  Lib: yes
  Exe: Y
  Tests: <Enter>
  Bench: y
  Custom prelude: <Enter> (relude, Relude)
  GHC versions: 8.2.2, 8.2.3, 8.2.4 -- to show error message
  GHC versions: 8.2.2
# Let's examine content of some generated files
$ cd demo-project
$ cat CHANGELOG.md
$ cat README.md
# Cool badges in README!
$ cat stack.yaml
$ cat stack-8.2.2.yaml
$ less demo-project.cabal
$ cat src/Prelude.hs
$ cat src/DemoProject.hs
$ cat benchmark/Main.hs
# Let's build project!
$ cabal new-build --enable-tests --enable-benchmarks
$ cabal new-bench
# Thanks for watching full demo!
```

Command for demo:

```shell
$ asciinema rec -t "Summoner CLI demo" -i 1 demo-cli.cast  # start recording
$ asciinema upload demo-cli.cast # upload demo
```