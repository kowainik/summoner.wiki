1. Install the `headroom` tool. You can get it from the [sources](https://github.com/vaclavsvejcar/headroom):
    ```shell
    hit clone vaclavsvejcar/headroom
    cd headroom
    cabal build
    ```
2. Summoner already has the configurations and template files for the `headroom` tool.
   Modify it if needed: 
    * [.headroom.yaml](https://github.com/kowainik/summoner/blob/main/.headroom.yaml) 
    * [headroom-templates/haskell.mustache](https://github.com/kowainik/summoner/blob/main/headroom-templates/haskell.mustache)
3. Run to update copyrights:
   ```shell
   headroom run
   ```
4. Check the diff on the correct updates:
   ```shell
   hit diff
   ```