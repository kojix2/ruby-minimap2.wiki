The maintenance procedure is as follows

1. A new version of [Minimap2](https://github.com/lh3/minimap2) will be released.
2. Update the version of Minimap2 in the Git submodule.
   * `git commit -m "Set minimap2 version to 2.XX"`
3. Check the [python directory](https://github.com/lh3/minimap2/tree/master/python) of Minimap2 and see what files have been changed. Apply the changes to ruby-minimap2.
   * Members of MapOpt are often added.
4. Check the [Makefile of Minimap2](https://github.com/lh3/minimap2/blob/master/Makefile) and if the Makefile has been changed, check if the [patch](https://github.com/kojix2/ruby-minimap2/blob/main/minimap2.patch) works correctly. If it does not work, create a new patch.
5. Check [minimap.h](https://github.com/lh3/minimap2/blob/master/minimap.h). Any changes to the structure?
6. (optional) Make fixes to accommodate changes in the Ruby language ecosystem.
7. Update the [version](https://github.com/kojix2/ruby-minimap2/blob/main/lib/minimap2/version.rb) of ruby-minimap2.
8. Release. 
    - Do **not** include the shared library in the gem.
    - rake minimap2:cleanall
9. Write a brief release note.